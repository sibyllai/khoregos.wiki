This guide takes you from zero to a governed Claude Code session in under five minutes.

## Prerequisites

- **Node.js 20+** installed.
- **Claude Code** installed and authenticated.
- A project directory that is a **git repository** (Khoregos uses git context for audit enrichment).

## 1. Install the CLI

```bash
npm install -g @sibyllai/khoregos
```

Verify:

```bash
k6s --version
```

The `k6s` binary is required — all hooks and the MCP server invoke it under the hood.

### Claude Code plugin (coming soon)

A native Claude Code plugin is pending review in the marketplace. Once approved, it will automate hook and MCP server registration, add a governance skill for agents, and provide slash commands (`/k6s-start`, `/k6s-status`, `/k6s-audit`, `/k6s-stop`) — reducing setup to two commands inside a Claude Code session.

**Benefits of the plugin over manual registration:**

- **Zero-touch setup.** No need for `k6s team start` to write to `.claude/settings.json` — the plugin handles hook and MCP server wiring automatically.
- **Governance skill.** Agents receive a structured skill prompt that teaches them how to use Khoregos MCP tools (boundaries, locks, context) without relying solely on `CLAUDE.md` injection.
- **Slash commands.** Operators can start, stop, and inspect governance sessions directly from the Claude Code interface without switching to a separate terminal.
- **Cleaner uninstall.** Plugin removal cleanly deregisters all hooks and MCP entries, whereas manual registration leaves artifacts in settings files.

Until the plugin is approved, `k6s team start` handles all registration automatically via direct filesystem writes to `.claude/settings.json`. Governance works fully without the plugin.

## 2. Initialize governance in your project

Navigate to any project you want to govern:

```bash
cd /path/to/your-project
k6s init
```

Or start from a named preset instead of the default:

```bash
k6s init --preset security-strict
k6s init --list-presets               # See all six presets
```

| Preset | Use case |
|--------|----------|
| `minimal` | Solo dev, experiments. Audit trail only, no boundaries. |
| `security-strict` | Secrets, credentials, PII. Strict enforcement, git-backed revert. |
| `compliance-soc2` | SOC 2 audit prep. Advisory enforcement, timestamping, long retention, SIEM stub. |
| `compliance-iso27001` | ISO 27001. Four-level data classification, timestamping, long retention. |
| `monorepo` | Multi-package repos. Per-package boundary rules with shared-types access. |
| `microservices` | Service-per-directory repos. Per-service boundary rules. |

This creates:

| Path | Purpose |
|------|---------|
| `k6s.yaml` | Governance configuration. Boundaries, gates, observability settings. |
| `.khoregos/` | Runtime directory. Contains `k6s.db` (SQLite database) and `signing.key` (HMAC key). |

When the Claude Code plugin becomes available, `k6s init` will detect it and skip registration prompts. Until then, registration is handled automatically by `k6s team start`.

The default configuration (no preset) includes:

- A catch-all boundary rule that flags `.env*`, `*.pem`, and `*.key` files as forbidden.
- A gate rule for dependency file changes (`package.json`, `requirements.txt`, etc.).
- A gate rule for security-sensitive file changes.

**Hardening compliance presets.** The `compliance-soc2` and `compliance-iso27001` presets ship with `strict_verify: false` on timestamping so they work without OpenSSL on PATH. Once your TSA certificate is installed, set `strict_verify: true` in `k6s.yaml` for full non-repudiation. The SOC 2 preset also includes a commented SIEM webhook stub next to the `webhooks` field — uncomment and configure it to forward governance events to your SIEM.

**Customizing monorepo and microservices presets.** The generated YAML includes placeholder boundary rules with example package/service names. Customize both the `pattern` field (agent name matching) and the `allowed_paths` field (file access scope) to match your repository layout.

## 3. Start a governed session

```bash
k6s team start "implement user authentication"
```

This:

1. Creates a **session record** in the SQLite database with your operator identity, hostname, git branch, and commit SHA.
2. Generates an **HMAC signing key** (if not already present) for audit trail integrity.
3. Injects **session-specific governance context** into `.claude/CLAUDE.md` (objective, boundaries, trace ID, resume context).
4. Registers hooks and MCP server in `.claude/settings.json` (this step will be handled automatically once the Claude Code plugin is available).
5. Logs a `session_start` audit event.

Now run Claude Code as you normally would:

```bash
claude "implement OAuth2 login with Google provider"
```

Or combine both steps:

```bash
k6s team start --run "implement OAuth2 login with Google provider"
```

Every tool invocation Claude makes is now automatically captured in the audit trail via hooks. If agents use the Khoregos MCP tools (which the injected `CLAUDE.md` instructs them to do), their actions get richer context: boundaries checked, locks acquired, context saved.

## 4. Inspect what happened

### Real-time dashboard

For a visual, real-time view of governance events, launch the dashboard:

```bash
k6s dashboard                                # Standalone.
k6s team start "objective" --dashboard       # Or alongside a session.
```

The dashboard opens at `http://localhost:6100` with live-updating audit events, cost tracking, agent status, and a sensitive review panel. See [Dashboard](Dashboard.md) for details.

### CLI inspection

While the session is running or after it completes:

```bash
# Show all audit events for the current session.
k6s audit show
k6s audit show --json

# Filter by severity.
k6s audit show --severity critical

# Filter by agent.
k6s audit show --agent frontend-dev

# Filter by event type.
k6s audit show --type tool_use

# Live-stream events as they happen.
k6s audit tail

# View token usage and costs.
k6s cost show
k6s cost show --by-agent

# View stored conversation transcripts.
k6s audit transcript
k6s audit transcript --role user --json

# Export the full trail.
k6s audit export --format json
k6s audit export --format csv
```

For automation, every structured command also supports global JSON mode:

```bash
k6s --json status
k6s --json team status
k6s --json session list
```

## 5. Verify audit integrity

The audit trail is HMAC-signed with a hash chain. Verify it has not been tampered with:

```bash
k6s audit verify
k6s audit verify --json --exit-code
```

This walks every event in the chain and confirms that each HMAC matches the expected value. Any gap, missing signature, or mismatch is reported.

Use `--exit-code` to fail CI immediately when the chain is broken.

## 6. Export the governance record

Export the session's governance data to files you can commit alongside your code:

```bash
k6s export --session latest --format git --output .governance/
git add .governance/
```

This creates structured JSON files, a YAML config snapshot, and a pre-rendered report under `.governance/sessions/<session-id>/`. Reviewers can read the report directly in a PR diff, and CI can verify the audit chain from the export without the local database.

## 7. Stop or resume the session

```bash
# Stop the current session.
k6s team stop

# Resume the most recent session (context is restored).
k6s team resume

# Resume a specific session by ID.
k6s team resume 01JABCDEF123456789
```

You can inspect resume targets in JSON with `k6s --json session list`.

When you resume, the previous session's context is injected into `CLAUDE.md` so agents have continuity.

## 8. Browse session history

```bash
# List all past sessions.
k6s session list

# Show details for a specific session.
k6s session show <session-id>

# Show the most recent session.
k6s session latest

# View saved context from a session.
k6s session context <session-id>
```

## What to do next

- **Customize boundaries** for your project. See [Configuration](Configuration.md).
- **Understand the audit trail** in depth. See [Audit trail](Audit-trail.md).
- **Review token usage and costs** with `k6s cost show`. See [CLI reference](CLI-reference.md).
- **Enable conversation transcript storage** with the `transcript` config section. See [Configuration](Configuration.md).
- **Use the real-time dashboard** for visual session monitoring. See [Dashboard](Dashboard.md).
