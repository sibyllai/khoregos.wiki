All Khoregos configuration lives in a single file: `k6s.yaml` at the root of your project. This file is created by `k6s init` with sensible defaults and is meant to be committed to version control.

---

## Full annotated example

```yaml
version: "1"

project:
  name: "my-web-app"
  description: "E-commerce platform with microservices"

session:
  context_retention_days: 90     # How long to keep saved context entries.
  audit_retention_days: 365      # How long to keep audit events before auto-pruning.
  session_retention_days: 365    # How long to keep completed sessions before pruning.
  end_on_claude_exit: true       # Complete the k6s session when Claude exits.

boundaries:
  # Frontend agents can only touch frontend code.
  - pattern: "frontend-*"
    allowed_paths:
      - "src/frontend/**"
      - "src/shared/**"
      - "tests/frontend/**"
      - "public/**"
    forbidden_paths:
      - ".env*"
      - "src/backend/auth/**"
    enforcement: advisory          # "advisory" logs violations; "strict" reverts them.

  # Backend agents stay in backend code.
  - pattern: "backend-*"
    allowed_paths:
      - "src/backend/**"
      - "src/shared/**"
      - "tests/backend/**"
    forbidden_paths:
      - ".env*"
      - "infrastructure/**"
    enforcement: advisory

  # Catch-all: every agent is blocked from secrets and keys.
  - pattern: "*"
    forbidden_paths:
      - ".env*"
      - "**/*.pem"
      - "**/*.key"
    enforcement: advisory
    max_tool_calls_per_session: 200  # Optional per-agent tool call limit.

gates:
  # Flag dependency file changes for human review.
  - id: dependency-approval
    name: "New Dependency Approval"
    trigger:
      file_patterns:
        - "package.json"
        - "requirements.txt"
        - "go.mod"
        - "Cargo.toml"
        - "**/pom.xml"
    approval_mode: manual
    timeout_seconds: 1800
    notify:
      - terminal

  # Flag security-sensitive file changes.
  - id: security-files
    name: "Security File Changes"
    trigger:
      file_patterns:
        - ".env*"
        - "**/auth/**"
        - "**/security/**"
        - "**/*.pem"
        - "**/*.key"
    approval_mode: manual
    notify:
      - terminal

observability:
  prometheus:
    enabled: false
    port: 9090
  opentelemetry:
    enabled: false
    endpoint: "http://localhost:4317"
  webhooks: []
    # - url: "https://hooks.slack.com/services/T00/B00/XXXX"
    #   events:
    #     - "gate_triggered"
    #     - "boundary_violation"
    #   secret: "$K6S_WEBHOOK_SECRET"

plugins: []
  # - name: "stegano"
  #   module: "k6s-plugin-stegano"
  #   config:
  #     api_url: "https://api.stegano.ai"
```

---

## Section reference

### `version`

**Type:** `string`
**Default:** `"1"`

Schema version for the configuration file. Currently always `"1"`.

### `project`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | Project name. Used in audit records and display. |
| `description` | string | No | Optional project description. |

### `session`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `context_retention_days` | number | `90` | Number of days to keep saved context entries before they are eligible for pruning. |
| `audit_retention_days` | number | `365` | Number of days to keep audit events. Events older than this are pruned on `k6s team start` and `k6s audit prune`. |
| `session_retention_days` | number | `365` | Number of days to keep completed sessions. Sessions older than this are pruned on `k6s team start` and `k6s audit prune`. |
| `end_on_claude_exit` | boolean | `true` | When true, ending or killing a Claude Code session automatically completes the k6s session and removes the daemon state. When false, the k6s session stays active and must be stopped explicitly with `k6s team stop`. |

### `boundaries`

An array of boundary rules. Each rule matches agents by name pattern and defines which paths they can and cannot access.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `pattern` | string | Required | Glob pattern matched against agent names. Use `"*"` for a catch-all. Use `"frontend-*"` to match all agents whose names start with `frontend-`. |
| `allowed_paths` | string[] | `[]` | Gitignore-style glob patterns. If non-empty, the agent can **only** modify files matching these patterns. |
| `forbidden_paths` | string[] | `[]` | Gitignore-style glob patterns. The agent is **never** allowed to modify files matching these patterns. Forbidden paths take precedence over allowed paths. |
| `enforcement` | `"advisory"` \| `"strict"` | `"advisory"` | `advisory` logs violations but allows the change. `strict` reverts the change via `git checkout` (requires git repo). |
| `max_tool_calls_per_session` | number | — | Optional. Maximum tool calls an agent matching this boundary may make per session. When exceeded, a `boundary_violation` event is logged once and MCP tools append a warning to responses. |

**How matching works:**

1. The agent name is matched against `pattern` using picomatch.
2. If the file matches any `forbidden_paths` pattern, the action is a violation.
3. If `allowed_paths` is non-empty and the file does not match any allowed pattern, the action is a violation.
4. The first matching boundary rule wins.

### `gates`

An array of gate rules. Gates flag sensitive operations for human review by generating `gate_triggered` audit events with `sensitive_needs_review` annotations.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `id` | string | Required | Unique identifier for this gate rule. |
| `name` | string | Required | Human-readable name. |
| `trigger.file_patterns` | string[] | `[]` | File patterns that trigger this gate when modified. |
| `trigger.event_types` | string[] | `[]` | Event types that trigger this gate. |
| `trigger.custom` | string | — | Plugin hook name for custom trigger logic. |
| `approval_mode` | `"manual"` \| `"auto-approve"` \| `"auto-deny"` | `"manual"` | How the gate resolves. Currently gates produce audit annotations (not blocking approvals). |
| `timeout_seconds` | number | `1800` | Timeout in seconds (30 minutes default). |
| `notify` | string[] | `["terminal"]` | Notification channels. |

**Important:** Gates in the current version produce passive audit annotations, not interactive blocking approvals. The `gate_triggered` events flag changes for post-hoc review during commit or PR review. Interactive blocking gates are a roadmap item.

### `observability`

#### `observability.prometheus`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | boolean | `false` | Enable the Prometheus metrics endpoint. |
| `port` | number | `9090` | Port for the `/metrics` endpoint. |

#### `observability.opentelemetry`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | boolean | `false` | Enable OpenTelemetry trace and metric export. |
| `endpoint` | string | `"http://localhost:4317"` | OTLP endpoint (gRPC or HTTP). |

#### `observability.webhooks`

An array of webhook configurations.

| Field | Type | Description |
|-------|------|-------------|
| `url` | string | HTTP endpoint to POST events to. |
| `events` | string[] | Which events to send. Empty means all events. |
| `secret` | string | HMAC secret for request signing. Supports `$ENV_VAR` syntax to read from environment variables. Secrets are redacted in config snapshots stored in the database. |

Webhook delivery behavior:

- Dispatch is asynchronous and fire-and-forget from the audit logger.
- Failed deliveries are retried up to 3 total attempts with exponential backoff delays of 1 second and 4 seconds.
- If `secret` is omitted, no `X-K6s-Signature` header is sent.

#### `observability.timestamping`

Configuration for RFC 3161 timestamp anchors generated by `k6s audit timestamp`.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | boolean | `false` | Enables timestamping configuration for audit workflows. |
| `authority_url` | string | `"https://freetsa.org/tsr"` | TSA endpoint used when requesting timestamp responses. |
| `interval_events` | number | `0` | When set to a positive integer N, the audit logger automatically creates a timestamp anchor every N events. `0` means manual only (via `k6s audit timestamp`). |
| `strict_verify` | boolean | `false` | Enables OpenSSL-backed strict verification of TSA responses. |
| `ca_cert_file` | string | — | Optional CA certificate path used by strict verification. Relative paths are resolved from the project root. |
| `tsa_cert_file` | string | — | Optional TSA signer certificate path used by strict verification. Relative paths are resolved from the project root. |

Automatic certificate installation in strict mode:

- When `strict_verify` is `true`, Khoregos first uses `ca_cert_file` and `tsa_cert_file` if they are configured and exist.
- If either file is missing, Khoregos attempts authority-based download using the origin of `authority_url`.
- Khoregos tries these CA endpoints in order: `/files/cacert.pem`, then `/cacert.pem`.
- Khoregos tries these TSA endpoints in order: `/files/tsa.crt`, then `/tsa.crt`.
- Downloaded certificates are cached at `.khoregos/timestamp-certs/<authority-host>/`.
- If a CA certificate is still unavailable after download attempts, strict verification fails with a user-facing error.

### `plugins`

An array of plugin declarations. Plugins are loaded at `k6s team start` and `k6s team resume`. See [Plugins](Plugins.md) for the full developer guide.

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Plugin name. Used in log prefixes (`[k6s:plugin:<name>]`). |
| `module` | string | ESM module to import. Accepts a relative path (`./plugins/foo.mjs`), absolute path, or npm package name (`k6s-plugin-foo`). |
| `config` | object | Arbitrary key-value configuration passed to the plugin factory function. |

**Security note:** If `module` is a relative path, add that path to `forbidden_paths` in your boundary rules to prevent agents from overwriting the plugin file. See [Security](Security.md) for details.

---

## Default configuration

When you run `k6s init`, the following configuration is generated:

- **One boundary rule** matching all agents (`"*"`), with `.env*`, `**/*.pem`, and `**/*.key` as forbidden paths.
- **Two gate rules**: one for dependency file changes and one for security-sensitive file changes.
- **Observability disabled** (Prometheus and OpenTelemetry off by default).
- **No webhooks or plugins**.

This default is designed to be safe and useful out of the box while requiring zero configuration for basic usage.

---

## Configuration presets

For common use cases, `k6s init --preset <name>` generates a complete `k6s.yaml` tuned for a specific security posture, compliance framework, or repository layout.

```bash
k6s init --preset security-strict
k6s init --preset compliance-soc2 --project-name icrc-pearl
k6s init --list-presets
```

| Preset | Enforcement | Retention | Timestamping | Classifications | Gates |
|--------|-------------|-----------|--------------|-----------------|-------|
| `minimal` | Advisory | 30 days | Off | None | None |
| `security-strict` | Strict | 730 days | Off | None | Dependency, security, infrastructure |
| `compliance-soc2` | Advisory | 365 days | On | Confidential, restricted | Dependency, security, infrastructure, governance config |
| `compliance-iso27001` | Advisory | 730 days | On | All four levels | Dependency, security, infrastructure |
| `monorepo` | Advisory | 365 days | Off | None | Dependency, security |
| `microservices` | Advisory | 365 days | Off | None | Dependency, security |

### Hardening compliance presets

The compliance presets (`compliance-soc2`, `compliance-iso27001`) are configured to work out of the box without requiring OpenSSL. Two settings should be hardened before production use:

1. **Enable strict timestamp verification.** Set `observability.timestamping.strict_verify` to `true` once the TSA certificate is installed on the host. The generated YAML includes a comment next to this field. See [Observability](Observability.md) for certificate auto-installation details.
2. **Configure the SIEM webhook (SOC 2).** The `compliance-soc2` preset places a commented webhook example directly above the `webhooks: []` field. Uncomment it, replace the URL and secret, and restart the session.

### Customizing structural presets

The `monorepo` and `microservices` presets generate placeholder boundary rules (`auth-*`, `payments-*`, `frontend-*` / `gateway-*`) that match agent names to directory scopes. Customize two things:

1. **`pattern`** — the glob that matches agent names. Agents must be named accordingly (e.g., `auth-agent`, `payments-worker`).
2. **`allowed_paths`** — the directories each agent is allowed to modify. Replace `packages/auth/**` or `services/auth/**` with your actual paths.

The generated YAML includes header comments explaining this. See [Boundaries and enforcement](Boundaries-and-enforcement.md) for pattern matching details.

---

## Environment variable resolution

Webhook secrets support environment variable references. If a secret value starts with `$`, Khoregos resolves it from `process.env` at runtime:

```yaml
webhooks:
  - url: "https://hooks.slack.com/..."
    secret: "$K6S_WEBHOOK_SECRET"
```

This avoids storing secrets in plain text in `k6s.yaml`. The resolved value is used for HMAC signing of webhook payloads. In database config snapshots, secrets are always replaced with `[REDACTED]`.

---

## Configuration validation

Khoregos validates `k6s.yaml` using Zod schemas at load time. If the configuration is malformed, the CLI will report a clear validation error with the path to the invalid field.
