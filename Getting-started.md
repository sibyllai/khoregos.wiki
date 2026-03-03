This guide takes you from zero to a governed Claude Code session in under five minutes.

## Prerequisites

- **Node.js 18+** installed.
- **Claude Code** installed and authenticated.
- A project directory that is a **git repository** (Khoregos uses git context for audit enrichment).

## 1. Install Khoregos

### Option A: Claude Code plugin (recommended)

Inside a Claude Code session, run:

```text
/plugin marketplace add sibyllai/khoregos
/plugin install khoregos@sibyllai
```

This registers hooks, MCP server, a governance skill, and slash commands (`/k6s-start`, `/k6s-status`, `/k6s-audit`, `/k6s-stop`) automatically. The `k6s` CLI must still be on your PATH for hooks and the MCP server to work.

### Option B: CLI only

Clone the repository and link the CLI globally:

```bash
git clone https://github.com/sibyllai/khoregos.git
cd khoregos/khoregos
npm install
npm run build
npm link
```

After this, the `k6s` command is available system-wide.

Verify:

```bash
k6s --version
```

## 2. Initialize governance in your project

Navigate to any project you want to govern:

```bash
cd /path/to/your-project
k6s init
```

This creates:

| Path | Purpose |
|------|---------|
| `k6s.yaml` | Governance configuration. Boundaries, gates, observability settings. |
| `.khoregos/` | Runtime directory. Contains `k6s.db` (SQLite database) and `signing.key` (HMAC key). |

If the Claude Code plugin is detected, `k6s init` confirms it and skips registration prompts. If the plugin is not detected, `k6s init` prints the commands to install it.

The default configuration includes:

- A catch-all boundary rule that flags `.env*`, `*.pem`, and `*.key` files as forbidden.
- A gate rule for dependency file changes (`package.json`, `requirements.txt`, etc.).
- A gate rule for security-sensitive file changes.

## 3. Start a governed session

```bash
k6s team start "implement user authentication"
```

This:

1. Creates a **session record** in the SQLite database with your operator identity, hostname, git branch, and commit SHA.
2. Generates an **HMAC signing key** (if not already present) for audit trail integrity.
3. Injects **session-specific governance context** into `.claude/CLAUDE.md` (objective, boundaries, trace ID, resume context).
4. If the Claude Code plugin is **not** installed, registers hooks and MCP server in `.claude/settings.json`. If the plugin **is** installed, skips this step (the plugin handles it).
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

While the session is running or after it completes:

```bash
# Show all audit events for the current session.
k6s audit show

# Filter by severity.
k6s audit show --severity critical

# Filter by agent.
k6s audit show --agent frontend-dev

# Filter by event type.
k6s audit show --type tool_use

# Live-stream events as they happen.
k6s audit tail

# Export the full trail.
k6s audit export --format json
k6s audit export --format csv
```

## 5. Verify audit integrity

The audit trail is HMAC-signed with a hash chain. Verify it has not been tampered with:

```bash
k6s audit verify
```

This walks every event in the chain and confirms that each HMAC matches the expected value. Any gap, missing signature, or mismatch is reported.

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
- **Set up observability** with Prometheus or OpenTelemetry. See [Observability](Observability.md).
- **Understand the architecture**. See [Architecture](Architecture.md).
