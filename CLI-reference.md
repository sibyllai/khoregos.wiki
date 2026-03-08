The `k6s` command is the primary interface for human operators. All governance operations -- session management, audit inspection, configuration -- happen through the CLI.

---

## Top-level commands

### JSON output and exit codes

Khoregos supports a global `--json` flag for structured commands:

```bash
k6s --json status
k6s --json team status
k6s --json session list
k6s --json audit show
```

When `--json` is active:

- Success payloads are written to stdout as parseable JSON.
- Errors are written to stderr as `{ "error": "...", "code": "..." }`.
- Formatting output (tables, colors, prose) is suppressed.

For pipeline gating, `--exit-code` is supported on:

- `k6s audit verify`.
- `k6s compliance checkpoint`.

### `k6s init`

Initialize governance in the current project directory.

```bash
k6s init
k6s init --force                      # Overwrite existing configuration.
k6s init --name my-app                # Set a custom project name.
k6s init --preset security-strict     # Use a named preset.
k6s init --list-presets               # List available presets and exit.
k6s init --preset compliance-soc2 --project-name acme-corp-project
```

**Options:**

| Flag                    | Description                                        |
| ----------------------- | -------------------------------------------------- |
| `-n, --name <name>`     | Project name (defaults to directory name).         |
| `--project-name <name>` | Override the project name in the generated config. |
| `--preset <name>`       | Use a named preset to generate `k6s.yaml`.         |
| `--list-presets`        | List available presets with descriptions and exit. |
| `-f, --force`           | Overwrite existing configuration.                  |

**Available presets:**

| Preset                | Description                                                           |
| --------------------- | --------------------------------------------------------------------- |
| `minimal`             | Bare minimum governance. Audit trail only, no boundaries.             |
| `security-strict`     | Strict enforcement on secrets and sensitive paths. Git-backed revert. |
| `compliance-soc2`     | SOC 2-aligned config with audit retention, gates, and reporting.      |
| `compliance-iso27001` | ISO 27001-aligned config with data classification and timestamping.   |
| `monorepo`            | Boundaries for a multi-package monorepo structure.                    |
| `microservices`       | Per-service boundaries for a microservices architecture.              |

When `--list-presets` is used with `--json`, outputs `{ "presets": [{ "name": "...", "description": "..." }] }`.

**What it does:**

- Creates `k6s.yaml` with the selected preset configuration, or default configuration when no preset is specified.
- Creates the `.khoregos/` directory with `k6s.db` (SQLite database) and `signing.key` (HMAC key).
- Detects whether the Khoregos Claude Code plugin is installed. If detected, confirms it. If not, prints the commands to install it (`/plugin marketplace add sibyllai/khoregos` and `/plugin install khoregos@sibyllai`).
- When a preset is used, the generated YAML includes a header comment identifying the preset and a link to the Configuration wiki page. Compliance presets include inline guidance comments for SIEM webhook setup and timestamping hardening. Monorepo and microservices presets include customization instructions for agent name patterns and path scopes.

**Prerequisites:** The current directory should be a git repository for full functionality (git context capture, strict enforcement).

### `k6s status`

Show the current governance status for the project.

```bash
k6s status
k6s --json status
```

Displays whether a session is active, the session ID, objective, and daemon state.

### `k6s --version`

Print the Khoregos version.

```bash
k6s --version
```

---

## Team commands

Manage governed agent team sessions.

### `k6s team start <objective>`

Start a new governed session.

```bash
k6s team start "implement user authentication with OAuth2"
```

**Options:**

| Flag          | Description                                               |
| ------------- | --------------------------------------------------------- |
| `--run`       | Also launch Claude Code with the objective as the prompt. |
| `--dashboard` | Launch the real-time audit dashboard in the background.   |

**What it does:**

1. Creates a session record with operator identity (`$USER`), hostname, git branch, git SHA, and a unique trace ID.
2. Snapshots and sanitizes the current `k6s.yaml` configuration.
3. Injects session-specific governance context into `.claude/CLAUDE.md` (objective, boundaries, trace ID).
4. If the Claude Code plugin is not installed, registers MCP server and hooks. If installed, skips this step.
5. Creates an atomic daemon state file (`.khoregos/daemon.state`).
6. Logs a `session_start` audit event.
7. Initializes webhook dispatch when `observability.webhooks` is configured.
8. Loads and initializes plugins when `plugins` is configured (calls `onSessionStart`).
9. Auto-prunes audit events older than the configured retention period.
10. Validates git repository precondition when strict enforcement is configured.

**Example with `--run`:**

```bash
k6s team start --run "build a REST API for user management"
```

### `k6s team stop`

Stop the current session.

```bash
k6s team stop
```

Marks the session as completed, calls plugin `onSessionStop` hooks, removes the daemon state file, stops the dashboard daemon (if running), and logs a `session_complete` event. If the Claude Code plugin is not installed, also unregisters hooks and MCP server from `.claude/settings.json`.

### `k6s team resume [session-id]`

Resume a previous session.

```bash
# Resume the most recent session.
k6s team resume

# Resume a specific session.
k6s team resume 01JABCDEF123456789
```

Injects the previous session's saved context into `CLAUDE.md` so agents have continuity. Creates a new session linked to the parent session. Loads plugins if configured.

### `k6s team status`

Show the status of the currently active session.

```bash
k6s team status
k6s --json team status
```

### `k6s team history`

List past sessions.

```bash
k6s team history
k6s --json team history
```

---

## Audit commands

Query, export, and verify the audit trail.

### `k6s audit show`

Display audit events.

```bash
k6s audit show
k6s --json audit show --severity critical
```

**Filters:**

| Flag                 | Description                                         | Example                  |
| -------------------- | --------------------------------------------------- | ------------------------ |
| `--session <id>`     | Filter by session ID.                               | `--session 01JABCDEF123` |
| `--agent <name>`     | Filter by agent name.                               | `--agent frontend-dev`   |
| `--type <type>`      | Filter by event type.                               | `--type tool_use`        |
| `--severity <level>` | Filter by severity (`info`, `warning`, `critical`). | `--severity critical`    |
| `--since <date>`     | Only events after this date.                        | `--since 2026-02-20`     |
| `--trace-id <id>`    | Filter by correlation trace ID.                     | `--trace-id abc123`      |
| `--limit <n>`        | Maximum number of events to show.                   | `--limit 50`             |

**Event types:**

`session_start`, `session_complete`, `agent_spawn`, `agent_complete`, `tool_use`, `dependency_added`, `dependency_removed`, `dependency_updated`, `file_create`, `file_modify`, `file_delete`, `task_create`, `task_update`, `task_complete`, `gate_triggered`, `boundary_violation`, `lock_acquired`, `lock_released`, `context_saved`, `log`, `system`.

**Output:** A formatted table showing timestamp, agent, event type, action, and severity. Critical events are highlighted.

### `k6s audit tail`

Live-stream audit events as they are recorded.

```bash
k6s audit tail
```

Polls the database and displays new events in real time. Useful during active agent sessions.

### `k6s audit export`

Export the audit trail to a file.

```bash
k6s audit export --format json
k6s audit export --format csv
```

**Options:**

| Flag              | Description                                 |
| ----------------- | ------------------------------------------- |
| `--format <fmt>`  | Output format: `json` or `csv`.             |
| `--session <id>`  | Export only events from a specific session. |
| `--output <path>` | Write to a file instead of stdout.          |

### `k6s audit prune`

Delete audit events older than the configured retention period.

```bash
k6s audit prune
```

**Options:**

| Flag                       | Description                                                                                                     |
| -------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `--dry-run`                | Show what would be deleted without deleting.                                                                    |
| `--before <date>`          | Override the audit event retention period with a specific cutoff date. When used alone, only events are pruned. |
| `--sessions-before <date>` | Delete completed sessions with `ended_at` before this date. When used alone, only sessions are pruned.          |

When no explicit date flags are provided, both events and sessions are pruned using their respective retention settings (`audit_retention_days` and `session_retention_days`).

### `k6s audit report`

Generate a structured Markdown report for a session.

```bash
k6s audit report --session latest
k6s audit report --session latest --output report.md
k6s --json audit report --session latest
```

**Options:**

| Flag                | Description                                                  |
| ------------------- | ------------------------------------------------------------ |
| `--session <id>`    | Session ID or `latest`. Defaults to `latest`.                |
| `--standard <name>` | Report standard: `generic` (default), `soc2`, or `iso27001`. |
| `--output <file>`   | Write to a file instead of stdout.                           |
| `--json`            | Emit a structured JSON report instead of Markdown.           |

Produces a Markdown document with session summary, agents, HMAC chain verification, event timeline, files modified, gate annotations, boundary violations, and event breakdowns by type and severity.

When `--standard soc2` or `--standard iso27001` is specified, the report includes a compliance mapping section that maps observed audit events to the relevant standard's control codes (SOC 2 Trust Services Criteria or ISO 27001 Annex A controls). Unmapped event types are listed for transparency.

When data classifications are configured, the report includes a data classification summary showing event counts and unique files per classification level.

### `k6s audit timestamp`

Create an RFC 3161 timestamp anchor for the latest signed audit chain state.

```bash
k6s audit timestamp --session latest
```

**Options:**

| Flag             | Description                                   |
| ---------------- | --------------------------------------------- |
| `--session <id>` | Session ID or `latest`. Defaults to `latest`. |

When `observability.timestamping.strict_verify` is enabled, Khoregos performs OpenSSL-backed strict verification and requires a CA certificate trust file.

- Khoregos uses configured `ca_cert_file` and `tsa_cert_file` values first when those files exist.
- If strict mode files are missing, Khoregos attempts authority-based certificate download from the `authority_url` origin and caches certificates under `.khoregos/timestamp-certs/<authority-host>/`.
- Strict verification fails with a user-facing error when no CA certificate can be resolved.
- For timestamping field reference and strict mode details, see `Configuration.md` under `observability.timestamping`.

### `k6s audit verify`

Verify the HMAC chain integrity of the audit trail.

```bash
k6s audit verify
k6s audit verify --from-export .governance/sessions/01JAB.../ --json --exit-code
k6s audit verify --from-export .governance/sessions/01JAB.../ --strict --signing-key key.hex
```

**Options:**

| Flag                   | Description                                                                                                              |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `--session <id>`       | Verify only a specific session's chain. Defaults to `latest`.                                                            |
| `--from-export <dir>`  | Verify from an exported session directory instead of the SQLite database. Reads `session.json` and `audit-trail.json`.   |
| `--strict`             | Re-verify the HMAC chain from raw exported events. Requires a signing key.                                               |
| `--signing-key <path>` | Path to the hex-encoded signing key for strict verification. Also reads from the `K6S_SIGNING_KEY` environment variable. |
| `--json`               | Output verification result as JSON.                                                                                      |
| `--exit-code`          | Exit with status 1 when verification fails. Useful for scripting and CI gating.                                          |

**From SQLite (default):** walks every event in sequence order and confirms that each HMAC matches the expected value. Reports gaps, missing HMACs, mismatches, and valid counts.

**From export (attested):** reads the pre-computed `chain_integrity` field from `session.json`. No signing key required. This is the lightweight CI path.

**From export (strict):** re-computes the full HMAC chain from the raw events in `audit-trail.json`. Requires the signing key via `--signing-key` or `K6S_SIGNING_KEY` (stored as a CI secret). This is the full-trust CI path.

### `k6s audit transcript`

View stored conversation transcript entries. Requires `transcript.store` to be set to `full` or `usage-only` in `k6s.yaml`.

```bash
k6s audit transcript
k6s audit transcript --role user
k6s audit transcript --session latest --limit 20 --json
```

**Options:**

| Flag             | Description                                         |
| ---------------- | --------------------------------------------------- |
| `--session <id>` | Session ID or `latest`. Defaults to `latest`.       |
| `--role <role>`  | Filter by message role (`user` or `assistant`).     |
| `--limit <n>`    | Maximum entries to show. Default `50`.              |
| `--offset <n>`   | Skip first N entries (for pagination). Default `0`. |
| `--json`         | Output in JSON format.                              |

The table output shows sequence number, timestamp, role, model, token counts, and a content preview. Entries that had PII redacted are marked with `[R]`.

---

## Compliance commands

### `k6s compliance checkpoint`

Generate a point-in-time compliance attestation for a session.

```bash
k6s compliance checkpoint --session latest
k6s compliance checkpoint --session latest --output checkpoint.md
k6s --json compliance checkpoint --session latest --exit-code
```

**Options:**

| Flag              | Description                                                           |
| ----------------- | --------------------------------------------------------------------- |
| `--session <id>`  | Session ID or `latest`. Defaults to `latest`.                         |
| `--output <file>` | Write attestation to a file instead of stdout.                        |
| `--json`          | Emit a structured JSON checkpoint payload.                            |
| `--exit-code`     | Exit with status 1 if chain is broken or unresolved violations exist. |

Produces a Markdown document summarizing:

- **Audit chain integrity.** HMAC chain verification status (valid/invalid, events checked, errors).
- **Boundary compliance.** Total violations, reverted count (strict enforcement), and unresolved count.
- **Sensitive file annotations.** Total gate events and observed event types.
- **Session summary.** Agent count, total event count, and session duration.
- **Attestation statement.** A timestamped provenance statement for compliance records.

Each checkpoint also logs a `system` audit event recording the checkpoint results, creating an audit trail of the auditing itself.

---

## Export commands

### `k6s export`

Export a session's governance data as structured files for git.

```bash
k6s export --format git --output .governance/
k6s export --format git --session 01JABCDEF123 --output .governance/
k6s export --format git --output .governance/ --json
```

**Options:**

| Flag             | Description                                                         |
| ---------------- | ------------------------------------------------------------------- |
| `--format <fmt>` | Export format. Currently only `git`. Required.                      |
| `--session <id>` | Session ID or `latest`. Defaults to `latest`.                       |
| `--output <dir>` | Output directory. Created if it doesn't exist. Required.            |
| `--json`         | Output export metadata as JSON instead of a human-readable summary. |

**What it creates:**

```
.governance/
├── README.md                        # Auto-generated index of exported sessions.
└── sessions/
    └── 01JABCDEF123/
        ├── session.json             # Session metadata and chain integrity attestation.
        ├── audit-trail.json         # Full HMAC-signed audit event log.
        ├── agents.json              # Agent records for this session.
        ├── violations.json          # Boundary violations.
        ├── context.json             # Saved context entries.
        ├── config-snapshot.yaml     # Sanitized k6s.yaml snapshot (secrets redacted).
        └── report.md               # Pre-rendered audit report.
```

The top-level `README.md` is updated on each export with a new row in the session index table. Re-exporting the same session is idempotent — the README row is not duplicated.

**Important:** `.governance/` should be committed to the repository. `.khoregos/` (runtime database and signing key) should remain in `.gitignore`. These are separate concerns: `.governance/` is the exported, shareable governance record; `.khoregos/` is the live runtime state.

---

## Session commands

Browse and manage session records.

### `k6s session list`

List all sessions.

```bash
k6s session list
k6s --json session list
```

### `k6s session show <session-id>`

Show detailed information for a session.

```bash
k6s session show 01JABCDEF123456789
k6s --json session show 01JABCDEF123456789
```

Displays: objective, state, operator, hostname, git branch/SHA, start/end times, trace ID, and event counts.

### `k6s session latest`

Show the most recent session.

```bash
k6s session latest
k6s --json session latest
```

### `k6s session context <session-id>`

View saved context entries for a session.

```bash
k6s session context 01JABCDEF123456789
```

Shows all key-value context entries that agents saved during the session via the `k6s_save_context` MCP tool.

### `k6s session delete <session-id>`

Delete a session and its associated data.

```bash
k6s session delete 01JABCDEF123456789
```

---

## Dashboard command

### `k6s dashboard`

Launch the real-time audit dashboard in the browser. See [Dashboard](Dashboard.md) for full details.

```bash
k6s dashboard
k6s dashboard --port 8080 --session latest
k6s dashboard --no-open --session 01JABCDEF123
```

**Options:**

| Flag              | Default     | Description                                      |
| ----------------- | ----------- | ------------------------------------------------ |
| `-p, --port <N>`  | `6100`      | HTTP port.                                       |
| `-H, --host <H>`  | `localhost` | Host to bind to.                                 |
| `--no-open`       | —           | Do not open browser automatically.               |
| `-s, --session <id>` | `latest` | Session ID to display. Resolves active or latest. |

The command blocks until Ctrl+C. To run the dashboard as a background daemon alongside a session, use `k6s team start --dashboard` instead.

---

## Telemetry commands

Diagnostics for the observability integration.

### `k6s telemetry smoke`

Run a smoke test to verify OpenTelemetry and Prometheus are configured correctly.

```bash
k6s telemetry smoke
```

### `k6s telemetry serve`

Start the telemetry daemon standalone (for debugging).

```bash
k6s telemetry serve
```

---

## MCP commands

### `k6s mcp serve`

Start the MCP server. This is normally invoked automatically by Claude Code, not by humans directly.

```bash
k6s mcp serve --project-root /path/to/project
```

---

## Cost commands

Track token usage and estimated costs for governed sessions.

### `k6s cost show`

Show token usage and estimated costs for a session.

```bash
k6s cost show
k6s cost show --session latest
k6s cost show --by-agent
k6s cost show --by-model
k6s --json cost show
```

**Options:**

| Flag             | Description                                   |
| ---------------- | --------------------------------------------- |
| `--session <id>` | Session ID or `latest`. Defaults to `latest`. |
| `--by-agent`     | Group costs by agent.                         |
| `--by-model`     | Group costs by model.                         |
| `--json`         | Output in JSON format.                        |

**Default output (summary):**

Shows total API calls, input tokens, output tokens, cache creation tokens, cache read tokens, and estimated cost in USD for the session.

**`--by-agent` output:**

A table with per-agent breakdowns: agent name, API calls, input tokens, output tokens, and cost.

**`--by-model` output:**

A table with per-model breakdowns: model name, API calls, input tokens, output tokens, and cost.

**How it works:**

Token usage is captured automatically from the Claude Code transcript JSONL file during `post-tool-use` hook processing. The transcript path is provided in every hook payload. Khoregos reads new entries incrementally (using a byte offset tracked per session) and extracts the `usage` block from assistant messages, which includes `input_tokens`, `output_tokens`, `cache_creation_input_tokens`, and `cache_read_input_tokens`.

Cost estimates use default pricing for Claude models (Opus, Sonnet, Haiku). The pricing accounts for standard input/output tokens as well as cache creation and cache read tokens at their respective rates.

---

## Hook commands (internal)

These are invoked by Claude Code hooks, not by humans. Documented here for completeness.

### `k6s hook post-tool-use`

Handles the `PostToolUse` hook. Reads the hook payload from stdin, correlates agent identity, classifies severity, checks gate patterns, detects dependency changes in `package.json`, logs audit events, and triggers configured webhooks through the audit pipeline.

### `k6s hook subagent-start`

Handles the `SubagentStart` hook. Registers a new agent in the database and logs an `agent_spawn` event.

### `k6s hook subagent-stop`

Handles the `SubagentStop` hook. Marks the agent as completed and logs an `agent_complete` event.

### `k6s hook session-stop`

Handles the `Stop` hook. Marks the session as completed and removes the daemon state.
