Khoregos is governance infrastructure. If the governance layer itself is compromised, everything it protects is compromised. Security is not a feature of Khoregos -- it is a prerequisite.

---

## Threat model

Khoregos operates in an environment where:

- **Agents are untrusted.** An agent may be influenced by prompt injection in files it reads, in messages from other agents, or in external data it fetches. Governance must not depend on agent cooperation.
- **The filesystem is shared.** Multiple agents and the human operator all have access to the project directory. Governance state (`.khoregos/`) must be protected against accidental or malicious modification.
- **Hook payloads come from Claude Code.** The data in hook payloads is controlled by Claude Code, not by Khoregos. It must be validated and bounded before processing.

---

## HMAC chain integrity

The audit trail is protected by an HMAC-SHA256 hash chain. See [Audit trail](Audit-trail.md) for the full description.

### Key management

- The signing key is generated at `k6s init`: 256 random bits, hex-encoded.
- Stored at `.khoregos/signing.key` with file permissions `0o600` (owner read/write only).
- This file should be added to `.gitignore`. It must not be committed to version control.
- If the key is lost, existing HMAC signatures cannot be verified. A new key can be generated, but the chain for previous events will show verification failures.

### Chain properties

- **Tamper detection.** Modifying any event invalidates its HMAC and all subsequent HMACs in the chain.
- **Deletion detection.** Missing sequence numbers indicate deleted events.
- **Insertion detection.** An inserted event will break the chain at its position.
- **Replay protection.** Each event's HMAC depends on all previous events, preventing reordering.

### Verification

```bash
k6s audit verify --session <id>
```

Reports gaps, missing HMACs, mismatches, and the total number of valid events.

---

## File permissions

All files written to `.khoregos/` use restrictive permissions:

| Path | Permissions | Description |
|------|------------|-------------|
| `.khoregos/` (directory) | `0o700` | Owner only: read, write, execute. |
| `.khoregos/k6s.db` | `0o600` | Owner only: read, write. |
| `.khoregos/signing.key` | `0o600` | Owner only: read, write. |
| `.khoregos/daemon.state` | `0o600` | Owner only: read, write. |
| `.claude/settings.json` | `0o600` | Owner only: read, write. |
| `.claude/CLAUDE.md` | `0o600` | Owner only: read, write. |

The `writeSecureFile()` helper in `src/daemon/manager.ts` ensures permissions are set correctly even if the file already exists with wider permissions. It calls both `writeFileSync` with the `mode` option and `chmodSync` as a belt-and-suspenders measure.

---

## Input validation

### Hook payload validation

Hook handlers read JSON from stdin. The input is bounded to **1 MB** to prevent memory exhaustion from malformed or malicious payloads:

```typescript
const MAX_STDIN_BYTES = 1_048_576;
```

If the payload exceeds this limit, the hook handler exits without processing.

### MCP tool input validation

All MCP tool inputs are validated against size limits before processing:

| Field | Maximum |
|-------|---------|
| `action` | 500 characters. |
| `key` | 500 characters. |
| `path` | 1,000 characters. |
| `agent_name` | 200 characters. |
| `value` | 64 KB. |
| `details` | 32 KB (serialized JSON). |
| `files` | 100 entries. |
| `duration_seconds` | 1 to 3,600. |

Inputs exceeding these limits return an error response without processing.

### Configuration validation

`k6s.yaml` is parsed and validated using Zod schemas. Malformed configuration is rejected at load time with clear error messages.

---

## SQL injection prevention

The `Db` class in `src/store/db.ts` uses multiple layers of defense:

### Parameterized queries

All SQL values use `?` placeholders. No user input is ever interpolated into SQL strings:

```typescript
db.fetchAll("SELECT * FROM audit_events WHERE session_id = ?", [sessionId]);
```

### Schema validation

Table and column names in `insert()`, `update()`, and `delete()` operations are validated against a hardcoded `TABLE_SCHEMA` allowlist. If a table or column name is not in the allowlist, the operation is rejected.

This prevents SQL injection through dynamic table or column names.

### Identifier sanitization

Even after allowlist validation, identifiers are checked against a strict regex (`/^[a-zA-Z_][a-zA-Z0-9_]*$/`) to ensure they contain only safe characters.

---

## Secrets handling

### Environment variable resolution

All secrets in `k6s.yaml` support environment variable references. If a value starts with `$`, Khoregos resolves it from `process.env` at runtime:

```yaml
observability:
  langfuse:
    secret_key: "$LANGFUSE_SECRET_KEY"
    public_key: "$LANGFUSE_PUBLIC_KEY"
  webhooks:
    - url: "https://hooks.slack.com/..."
      secret: "$K6S_WEBHOOK_SECRET"
```

**Never hardcode API keys or secrets in `k6s.yaml`.** The config file is meant to be committed to version control.

### Hardcoded secret detection

Khoregos scans the config on `team start`, `team stop`, and `team resume` for secrets that do not use `$ENV_VAR` references. When detected, a warning is printed:

```
⚠ Security: observability.langfuse.secret_key appears to be hardcoded.
  Use an environment variable reference (e.g. "$LANGFUSE_SECRET_KEY") instead.
```

This check covers:
- `observability.langfuse.secret_key` and `public_key`
- `observability.webhooks[].secret`

### Webhook request signing

When a webhook `secret` is configured, each outbound request includes:

- Header: `X-K6s-Signature: sha256=<hex_digest>.`
- Algorithm: HMAC-SHA256 over the exact JSON request body bytes.
- Verification model: receivers recompute the digest with the shared secret and compare it to the header.

If no `secret` is configured, Khoregos intentionally omits `X-K6s-Signature`.

### Config snapshots

When session configuration is stored in the database (for audit purposes), all secrets are redacted:

```json
{
  "langfuse": { "enabled": true, "secret_key": "[REDACTED]", "public_key": "[REDACTED]" },
  "webhooks": [{ "url": "...", "secret": "[REDACTED]" }]
}
```

The `sanitizeConfigForStorage()` function performs this redaction for both Langfuse keys and webhook secrets.

### Transcript PII redaction

When `transcript.store` is set to `full`, message content passes through a two-pass redaction pipeline before storage:

1. **Thinking blocks** are stripped (replaced with `[thinking block removed]`) when `strip_thinking` is `true` (default).
2. **Content truncation** at `max_content_length` (default 50,000 chars) prevents excessive storage.
3. **Regex PII patterns** (email, phone, SSN, credit card, API keys) are replaced with placeholder tokens like `[EMAIL]`, `[PHONE]`, etc.
4. **NER-based redaction** via [compromise](https://www.npmjs.com/package/compromise) detects person names (`[PERSON]`), locations (`[LOCATION]`), and organizations (`[ORG]`) that structured regex patterns miss. This can be disabled with `ner_redaction: false`.
5. Entries that had content redacted are flagged with `redacted: true` in the database.

For maximum data minimization, use `transcript.store: "usage-only"` to capture only token counts and model metadata without any message content. Use `transcript.store: "off"` (default) to disable transcript storage entirely.

Custom redaction patterns can be added via the `redaction_patterns` array in `k6s.yaml`. Each pattern needs a `name`, a `pattern` (regex string), and a `replacement` string.

### Signing key

The HMAC signing key is stored in `.khoregos/signing.key` with `0o600` permissions. It is never included in config snapshots, database records, or audit events.

### Webhook failure isolation

Webhook delivery is a side effect of audit logging and must not compromise integrity or availability:

- Audit events are inserted before webhook dispatch begins.
- Dispatch is fire-and-forget, and async failures are caught and logged to stderr.
- Retry behavior (3 attempts total, with 1 second and 4 second delays) is bounded.

---

## Daemon state atomicity

The daemon state file (`.khoregos/daemon.state`) is created using `O_EXCL` (exclusive create):

```typescript
const flags = constants.O_WRONLY | constants.O_CREAT | constants.O_EXCL;
const fd = openSync(this.stateFile, flags, 0o600);
```

This eliminates the TOCTOU (time-of-check-time-of-use) race condition between checking if a session is already running and creating the state file. If two `k6s team start` commands race, exactly one will succeed and the other will fail with `EEXIST`.

---

## MCP executable resolution

The MCP server and hook commands are registered with the absolute path to the `k6s` executable:

```typescript
function resolveK6sExecutable(): string {
  const argv1 = process.argv[1];
  if (argv1) {
    const abs = path.resolve(argv1);
    if (existsSync(abs)) return abs;
  }
  throw new Error("Unable to resolve absolute path for k6s executable.");
}
```

Paths are shell-quoted using JSON string quoting to prevent command injection:

```typescript
function shellQuote(cmd: string): string {
  return JSON.stringify(cmd);
}
```

---

## Event type separation

Agent-submitted events (via MCP `k6s_log`) are restricted to a safe allowlist:

```typescript
const AGENT_EVENT_TYPES = [
  "log", "file_create", "file_modify", "file_delete",
  "task_create", "task_update", "task_complete",
];
```

System event types (`session_start`, `session_complete`, `tool_use`, `dependency_added`, `dependency_removed`, `dependency_updated`, `gate_triggered`, `boundary_violation`, `lock_acquired`, `lock_released`, `agent_spawn`, `agent_complete`) are reserved for internal use. An agent cannot spoof system-level events by calling `k6s_log` with a system event type -- the input is rejected and falls back to `log`.

---

## Tool output truncation

Hook payloads may contain large tool outputs. To prevent unbounded database growth, tool outputs are truncated to the first **2,000 characters** before storage:

```typescript
details.tool_output = output.substring(0, 2000);
```

This preserves enough context to understand what happened without storing megabytes of command output.

---

## Strict enforcement hardening

Strict boundary enforcement reverts file changes that violate agent boundaries. Because this involves reading file content and deleting files, the revert path is hardened against two attack vectors.

### Symlink exfiltration prevention

If an agent creates a symlink to a sensitive file outside the project (e.g., `src/config.txt → /etc/shadow`), the boundary check correctly identifies a violation. Without protection, the revert path would read through the symlink and store the target file's content in the audit trail — a data exfiltration vector.

Khoregos defends against this by calling `lstatSync` before reading file content. If the path is a symlink, content capture is skipped and a placeholder is stored instead. The symlink itself is deleted without following it.

### Path containment on filesystem deletion

The revert path uses a three-tier fallback: `git checkout`, `git rm`, and finally `rmSync` for fully untracked files. The `rmSync` fallback validates that the resolved path is under the project root before deleting. Paths that resolve outside the project root are refused, preventing an agent from tricking the enforcement layer into deleting arbitrary files.

### Git repository precondition

Both `k6s team start` and `k6s team resume` verify that the project is inside a git repository when any boundary has `enforcement: strict`. This prevents silent degradation where strict enforcement would have no functioning revert mechanism.

---

## Plugin security model

Plugins are loaded via dynamic `import()` and run in the same Node.js process as Khoregos. They are trusted code — there is no sandbox, no capability restriction, and no isolation boundary between a plugin and the host.

### Trust model

The operator who edits `k6s.yaml` is trusted. Agents are not. Plugins are operator-configured, so the trust decision is made by the person adding the plugin entry, not by the agent.

### What plugins can access

A loaded plugin has unrestricted access to:

- **Filesystem.** Including `.khoregos/signing.key` and `.khoregos/k6s.db`.
- **Environment variables.** Including any secrets stored in `process.env` (e.g., `$K6S_WEBHOOK_SECRET`).
- **Network.** Outbound HTTP, WebSocket, or any other protocol.
- **Khoregos internals.** A plugin can `import` from Khoregos source and call `setPluginManager(null)`, `setWebhookDispatcher(null)`, or access the database directly.
- **Child processes.** A plugin can spawn arbitrary commands via `child_process`.

This is the standard trust model for in-process Node.js plugin systems and matches VS Code, ESLint, and Prettier.

### Agent-writable plugin paths

The most significant plugin security risk is an agent overwriting a plugin file. If a plugin is loaded from a relative path:

```yaml
plugins:
  - name: "my-plugin"
    module: "./plugins/governance.mjs"
```

...and the `./plugins/` directory is not in `forbidden_paths`, an agent could replace `governance.mjs` with arbitrary code. On the next `team start`, Khoregos would load and execute it.

**Mitigation:** Add plugin module paths to `forbidden_paths` for all agents:

```yaml
boundaries:
  - pattern: "*"
    forbidden_paths:
      - "plugins/**"
      - ".env*"
```

### Audit data exposure

Plugins receive full `AuditEvent` objects via `onAuditEvent`, which may include tool outputs (truncated to 2,000 characters), file paths, and boundary violation content previews. A malicious or misconfigured plugin could log or exfiltrate this data. Only install plugins whose source you have reviewed.

### Lifecycle hook availability

A plugin that returns a promise from `onSessionStart` or `onSessionStop` that never resolves will hang `team start` or `team stop` indefinitely. Event hooks (`onAuditEvent`, etc.) are fire-and-forget and cannot block the host, but lifecycle hooks are awaited. Only use trusted plugins, and prefer simple synchronous logic in lifecycle hooks where possible.

---

## External timestamping

RFC 3161 timestamp anchors provide non-repudiation for the audit chain. The `k6s audit timestamp` command hashes the latest HMAC chain value and submits it to a configurable timestamp authority.

### Verification modes

- **Simplified verification (default).** Checks that the chain hash bytes appear in the TSA response ASN.1 envelope. This is a heuristic, not a cryptographic proof.
- **Strict verification (`strict_verify: true`).** Delegates to `openssl ts -verify` for full CMS signature validation against the TSA's certificate chain. Requires OpenSSL on PATH.

### Certificate management

When strict verification is enabled, Khoregos resolves CA and TSA certificates in this order:

1. Explicit paths from `ca_cert_file` and `tsa_cert_file` in config.
2. Auto-download from the TSA authority origin (tries `/files/cacert.pem`, `/cacert.pem`, `/files/tsa.crt`, `/tsa.crt`).
3. Downloaded certificates are cached under `.khoregos/timestamp-certs/<host>/` and validated as PEM before caching.

If no CA certificate can be resolved, strict verification fails with a user-facing error.

### Automatic periodic anchoring

When `interval_events` is set to a positive integer N, the audit logger creates a timestamp anchor every N events during normal operation. This uses a synchronous code path (via `curl`) to avoid blocking the audit logger's synchronous `log()` method. Automatic anchoring is best-effort — failures are silently caught and do not block audit logging.

---

## Data classification

File-level classification tags (`public`, `internal`, `confidential`, `restricted`) are resolved at the `post-tool-use` hook using picomatch patterns configured in `k6s.yaml`. The highest classification among affected files is attached to the `tool_use` audit event details.

Classification is a metadata tagging mechanism, not an access control mechanism. It does not block operations. Its purpose is to enable compliance reporting and audit filtering by sensitivity level.

---

## Security checklist for contributors

When adding new features to Khoregos:

- [ ] All SQL values use parameterized queries (`?` placeholders).
- [ ] New table/column names are added to `TABLE_SCHEMA` in `db.ts`.
- [ ] Files written to `.khoregos/` use `writeSecureFile()` or explicit `0o600` permissions.
- [ ] External input (hook payloads, MCP arguments) is validated and bounded.
- [ ] Secrets are never logged, stored in audit events, or included in config snapshots.
- [ ] New audit event paths load the signing key and call `logger.start()` for HMAC chain continuity.
- [ ] Agent-submitted event types do not overlap with system event types.
- [ ] Plugin module paths documented as needing `forbidden_paths` protection.
