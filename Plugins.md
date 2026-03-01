Khoregos has a plugin system that lets organizations extend governance with custom logic. Plugins receive audit events, session lifecycle callbacks, and boundary violations, and can use them to integrate with external systems, enforce custom rules, or enrich the governance trail.

---

## Why plugins

Out of the box, Khoregos provides a fixed set of governance behaviors: audit logging, boundary enforcement, gate annotations, webhooks. These cover the common cases, but organizations often have specific requirements:

- Forward audit events to a SIEM or incident management platform.
- Enforce domain-specific rules (e.g., "no database migrations without a rollback script").
- Generate custom metrics or alerts based on agent behavior.
- Integrate with internal approval workflows.

Plugins let you add this logic without forking or patching Khoregos.

---

## How plugins work

A plugin is a Node.js ESM module that default-exports a factory function. The factory receives the plugin's config from `k6s.yaml` and returns an object with optional hook methods.

Plugins are loaded at `k6s team start` (and `k6s team resume`) and torn down at `k6s team stop`. They run in the same process as the Khoregos CLI.

### Lifecycle

1. Operator adds a plugin to `k6s.yaml`.
2. `k6s team start` calls `import()` on the module path and invokes the factory.
3. `onSessionStart` is called (awaited).
4. During the session, event hooks fire as audit events are logged.
5. `k6s team stop` calls `onSessionStop` (awaited), then unloads the plugin.

---

## Writing a plugin

### Minimal example

```javascript
// my-plugin.mjs
export default function createPlugin(config) {
  return {
    name: "my-plugin",

    onSessionStart(ctx) {
      ctx.log("session started");
    },

    onSessionStop(ctx) {
      ctx.log("session stopped");
    },

    onAuditEvent(ctx, event) {
      if (event.severity === "critical") {
        ctx.log(`critical event: ${event.action}`);
      }
    },
  };
}
```

### Registering the plugin

Add it to `k6s.yaml`:

```yaml
plugins:
  - name: "my-plugin"
    module: "./my-plugin.mjs"
    config:
      verbose: true
```

The `module` field accepts:

- A relative path (`./plugins/my-plugin.mjs`) — resolved from the project root.
- An absolute path (`/usr/local/lib/k6s-plugins/my-plugin.mjs`).
- An npm package name (`k6s-plugin-siem`) — resolved from `node_modules`.

### The context object

Every hook receives a `K6sPluginContext`:

| Field | Type | Description |
|-------|------|-------------|
| `sessionId` | `string` | The active session ID. |
| `projectRoot` | `string` | Absolute path to the project directory. |
| `config` | `Record<string, unknown>` | The `config` object from the plugin's `k6s.yaml` entry. |
| `log` | `(message: string) => void` | Writes to stderr with the plugin name prefix: `[k6s:plugin:my-plugin] message`. |

The `log` function is the recommended way for plugins to emit diagnostic output. It does not write to the audit trail.

---

## Available hooks

### Session lifecycle (awaited)

These hooks are called sequentially and awaited. If a plugin's lifecycle hook is async, Khoregos waits for it to resolve before proceeding. Use these for setup and teardown.

| Hook | When it fires |
|------|---------------|
| `onSessionStart(ctx)` | After session creation, before hooks are registered. |
| `onSessionStop(ctx)` | After session is marked complete, before cleanup. |

### Event hooks (fire-and-forget)

These hooks are called synchronously. If a hook returns a promise, errors are caught via `.catch()` but the promise is not awaited. Event hooks must never block the audit pipeline.

| Hook | When it fires | Payload |
|------|---------------|---------|
| `onAuditEvent(ctx, event)` | After every audit event is persisted. | `AuditEvent` |
| `onToolUse(ctx, event)` | After a `tool_use` event is logged. | `AuditEvent` |
| `onGateTrigger(ctx, event)` | After a `gate_triggered` event is logged. | `AuditEvent` |
| `onBoundaryViolation(ctx, violation)` | After a boundary violation is recorded. | `BoundaryViolation` |

All hooks are optional. Implement only the ones you need.

---

## Error handling

Plugins are isolated from each other and from the host process:

- If a plugin's factory throws, the plugin is skipped and the remaining plugins still load.
- If an event hook throws synchronously, the error is caught and logged. Other plugins continue.
- If an event hook returns a rejected promise, the rejection is caught and logged.
- If a lifecycle hook (`onSessionStart`/`onSessionStop`) throws, the error is caught and logged. The session still starts or stops.

A plugin cannot crash the audit logging pipeline.

---

## Example: SIEM forwarder

A plugin that forwards critical events to an external SIEM endpoint:

```javascript
// k6s-plugin-siem.mjs
export default function createPlugin(config) {
  const endpoint = config.endpoint;
  const apiKey = process.env[config.api_key_env] ?? "";

  return {
    name: "siem-forwarder",

    onAuditEvent(ctx, event) {
      if (event.severity !== "critical" && event.severity !== "warning") return;

      fetch(endpoint, {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
          "Authorization": `Bearer ${apiKey}`,
        },
        body: JSON.stringify({
          source: "khoregos",
          session_id: ctx.sessionId,
          event_type: event.eventType,
          action: event.action,
          severity: event.severity,
          timestamp: event.timestamp,
        }),
      }).catch((err) => {
        ctx.log(`siem delivery failed: ${err.message}`);
      });
    },
  };
}
```

Configuration:

```yaml
plugins:
  - name: "siem-forwarder"
    module: "./plugins/k6s-plugin-siem.mjs"
    config:
      endpoint: "https://siem.internal.corp/api/events"
      api_key_env: "SIEM_API_KEY"
```

---

## Example: custom gate enforcement

A plugin that logs a warning when agents modify database migration files without a corresponding rollback:

```javascript
// k6s-plugin-migration-guard.mjs
import { readdirSync } from "node:fs";
import path from "node:path";

export default function createPlugin(config) {
  const migrationsDir = config.migrations_dir ?? "db/migrations";

  return {
    name: "migration-guard",

    onToolUse(ctx, event) {
      const files = event.filesAffected;
      if (!files) return;

      for (const file of files) {
        if (!file.startsWith(migrationsDir)) continue;
        if (!file.includes("up.")) continue;

        const rollbackFile = file.replace("up.", "down.");
        const fullPath = path.join(ctx.projectRoot, rollbackFile);
        try {
          readdirSync(path.dirname(fullPath));
        } catch {
          ctx.log(`migration ${file} has no rollback counterpart at ${rollbackFile}`);
        }
      }
    },
  };
}
```

---

## Where hooks fire

Khoregos has two process types at runtime:

- The **main CLI process** (`k6s team start`), which is long-lived during session setup and teardown.
- **Hook subprocesses** (`k6s hook post-tool-use`, etc.), which are short-lived processes spawned by Claude Code after every tool call.

Plugins are loaded in the main CLI process only. Hook subprocesses do not load plugins. This means:

- `onSessionStart` and `onSessionStop` fire in the main process.
- `onAuditEvent` fires in the main process for events logged during `team start`, `team stop`, and `team resume`. It does **not** fire for events logged in hook subprocesses (which are the majority of events during a session).
- `onToolUse`, `onGateTrigger`, and `onBoundaryViolation` currently only fire if dispatched from the main process.

For plugins that need to react to every audit event in real time, use [webhooks](Observability.md) instead. Webhooks are configured per-hook-subprocess and fire for every event.

A future enhancement may add a long-lived plugin daemon that receives events via IPC or database polling, enabling plugins to react to all events including those from hook subprocesses.

---

## Security considerations

Plugins run in the same Node.js process as Khoregos. They have full access to the filesystem, environment variables, network, and Khoregos internals. This is the standard trust model for in-process plugin systems (similar to VS Code extensions, ESLint plugins, or Babel plugins).

Before installing a plugin:

- **Review its source code.** A plugin can read `.khoregos/signing.key`, access `process.env`, or make network requests. Only install plugins you trust.
- **Protect plugin files from agents.** If a plugin is loaded from a relative path (e.g., `./plugins/my-plugin.mjs`), add that path to `forbidden_paths` in your boundary rules. Otherwise, an agent could overwrite the plugin file with malicious code that runs on the next `team start`.
- **Use environment variables for secrets.** Never hardcode API keys in plugin config. Use the `process.env` pattern shown in the SIEM example above.

See [Security](Security.md) for the full plugin security model.
