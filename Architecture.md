## Design philosophy

Khoregos is built on a single guiding constraint: **never patch or monkey-patch Claude Code**. Anthropic's internals are not a stable API. Any integration that hooks into private interfaces will break without notice. Instead, Khoregos uses three durable, public integration surfaces.

## Three integration surfaces

### 1. MCP server (cooperative)

Khoregos runs as a Model Context Protocol server. Agents connect to it and call governance tools: logging actions, acquiring file locks, saving persistent context, checking boundary rules. This is the **cooperative** channel -- agents that follow the governance instructions in `CLAUDE.md` use MCP tools voluntarily.

### 2. Claude Code hooks (non-cooperative)

Claude Code fires lifecycle hooks after agent actions: `post-tool-use`, `subagent-start`, `subagent-stop`, and `session-stop`. Khoregos registers handlers for all four. Even if an agent ignores MCP tools entirely, every tool invocation still gets captured in the audit trail through hooks.

This is the **safety net**. Governance does not depend on agent compliance.

### 3. Filesystem observation (lifecycle)

`k6s team start` manages the session lifecycle by injecting governance rules into `.claude/CLAUDE.md`, registering the MCP server and hooks in `.claude/settings.json`, and creating the daemon state file. `k6s team stop` cleans up. This is the **lifecycle** channel.

## System architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                         HUMAN OPERATOR                               │
│                  (CLI, future dashboard, webhooks)                   │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌───────────┐   ┌──────────────────────────────────────────────┐    │
│  │  k6s CLI  │──►│         K6S GOVERNANCE ENGINE                │    │
│  │(Commander)│   │                                              │    │
│  └───────────┘   │  ┌──────────┐ ┌──────────┐ ┌──────────────┐  │    │
│                  │  │  Audit   │ │ Boundary │ │    State     │  │    │
│                  │  │  Logger  │ │ Enforcer │ │   Manager    │  │    │
│                  │  └──────────┘ └──────────┘ └──────────────┘  │    │
│                  │  ┌──────────┐ ┌──────────┐ ┌──────────────┐  │    │
│                  │  │   Lock   │ │ Severity │ │   Signing    │  │    │
│                  │  │ Manager  │ │Classifier│ │   Engine     │  │    │
│                  │  └──────────┘ └──────────┘ └──────────────┘  │    │
│                  │  ┌──────────┐ ┌──────────────────────────┐   │    │
│                  │  │  Event   │ │  Telemetry (OTel +       │   │    │
│                  │  │   Bus    │ │  Prometheus)             │   │    │
│                  │  └──────────┘ └──────────────────────────┘   │    │
│                  │  ┌──────────────────────────────────────┐    │    │
│                  │  │      SQLite (.khoregos/k6s.db)       │    │    │
│                  │  └──────────────────────────────────────┘    │    │
│                  └──────────────────────────────────────────────┘    │
│                        │                    │                        │
│               ┌────────┘                    └────────┐               │
│               ▼                                      ▼               │
│  ┌─────────────────────┐              ┌──────────────────────┐       │
│  │     MCP Server      │              │  Filesystem Watcher  │       │
│  │  (governance tools  │              │  (chokidar-based,    │       │
│  │   for agents)       │              │   gate pattern       │       │
│  │                     │              │   matching)          │       │
│  └──────────┬──────────┘              └──────────┬───────────┘       │
│             │                                    │                   │
├─────────────┼────────────────────────────────────┼───────────────────┤
│             ▼                                    ▼                   │
│  ┌───────────────────────────────────────────────────────────────┐   │
│  │              CLAUDE CODE + NATIVE AGENT TEAMS                 │   │
│  │                                                               │   │
│  │  Lead Agent ──► Teammate 1                                    │   │
│  │              ──► Teammate 2                                   │   │
│  │              ──► Teammate N                                   │   │
│  │                                                               │   │
│  │  Hook events (post-tool-use, subagent-start/stop, stop)       │   │
│  └───────────────────────────────────────────────────────────────┘   │
│                                                                      │
├──────────────────────────────────────────────────────────────────────┤
│                      EXPORT / INTEGRATION                            │
│  ┌───────────────┐  ┌──────────────┐  ┌──────────────┐               │
│  │ OpenTelemetry │  │  Prometheus  │  │   Webhooks   │               │
│  │  (OTLP)       │  │  (/metrics)  │  │  (HTTP POST) │               │
│  └───────────────┘  └──────────────┘  └──────────────┘               │
└──────────────────────────────────────────────────────────────────────┘
```

## Session lifecycle

A governed session follows this flow:

```
k6s team start "objective"
  │
  ├── Create session record (operator, hostname, git branch/SHA, trace ID).
  ├── Snapshot and sanitize k6s.yaml config.
  ├── Generate/load HMAC signing key.
  ├── Inject governance section into .claude/CLAUDE.md.
  ├── Register MCP server in .claude/settings.json and .mcp.json.
  ├── Register Claude Code hooks (PostToolUse, SubagentStart, SubagentStop, Stop).
  ├── Create atomic daemon state file (.khoregos/daemon.state).
  ├── Log session_start audit event (HMAC-signed).
  └── Auto-prune old audit events per retention policy.

claude "prompt"
  │
  ├── Agent reads CLAUDE.md, sees governance instructions.
  ├── Agent calls MCP tools (k6s_log, k6s_acquire_lock, k6s_save_context...).
  │     └── MCP server validates input, logs to audit trail.
  └── Every tool use fires post-tool-use hook:
        ├── Read hook payload from stdin (1 MB limit).
        ├── Correlate Claude session_id to agent record.
        ├── Classify severity (info / warning / critical).
        ├── Check gate patterns for sensitive file matches.
        ├── Log tool_use audit event (HMAC-signed, chained).
        └── Record tool duration metric.

k6s team stop
  │
  ├── Log session_complete event.
  ├── Mark session as completed.
  └── Remove daemon state file.
```

## Component responsibilities

| Component               | Responsibility                                                                                                                                                       | Key file                         |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------- |
| **Audit Logger**        | Append-only event recording with HMAC chain, severity, sequence numbers.                                                                                             | `src/engine/audit.ts`            |
| **State Manager**       | Session, agent, and context CRUD. Session resumption with context generation.                                                                                        | `src/engine/state.ts`            |
| **Boundary Enforcer**   | Per-agent path access control using picomatch glob patterns.                                                                                                         | `src/engine/boundaries.ts`       |
| **File Lock Manager**   | SQLite-based exclusive file locks with expiration.                                                                                                                   | `src/engine/locks.ts`            |
| **Severity Classifier** | Rule-based event classification into info/warning/critical.                                                                                                          | `src/engine/severity.ts`         |
| **Signing Engine**      | HMAC-SHA256 key management, chain computation, verification.                                                                                                         | `src/engine/signing.ts`          |
| **Event Bus**           | In-process pub/sub for internal event routing.                                                                                                                       | `src/engine/events.ts`           |
| **Telemetry**           | OpenTelemetry SDK initialization, Prometheus metrics, OTLP export.                                                                                                   | `src/engine/telemetry.ts`        |
| **Langfuse**            | LLM observability: session traces, agent spans, tool-use generations with token usage and cost.                                                                      | `src/engine/langfuse.ts`         |
| **MCP Server**          | Governance tools exposed to agents via Model Context Protocol.                                                                                                       | `src/mcp/server.ts`              |
| **Filesystem Watcher**  | File change monitoring, gate pattern matching via chokidar.                                                                                                          | `src/watcher/fs.ts`              |
| **Transcript Reader**   | Incremental JSONL parser for Claude Code transcripts. Extracts token usage per tool call.                                                                            | `src/engine/transcript.ts`       |
| **Cost Estimator**      | Token-to-USD estimation with per-model pricing for Claude Opus, Sonnet, and Haiku.                                                                                   | `src/engine/cost.ts`             |
| **Transcript Store**    | Conversation transcript ingestion with PII redaction and thinking-block stripping.                                                                                   | `src/engine/transcript-store.ts` |
| **Redaction Engine**    | Two-pass PII redaction: configurable regex patterns + NER via [compromise](https://www.npmjs.com/package/compromise) for person names, locations, and organizations. | `src/engine/redaction.ts`        |
| **Daemon Manager**      | State file management, CLAUDE.md injection, MCP/hook registration.                                                                                                   | `src/daemon/manager.ts`          |
| **SQLite Store**        | Schema-validated database wrapper with WAL mode.                                                                                                                     | `src/store/db.ts`                |
| **Migrations**          | Database schema versioning (currently v7).                                                                                                                           | `src/store/migrations.ts`        |

## Data storage

Khoregos uses **SQLite** as its primary store. The database lives at `.khoregos/k6s.db` within the governed project.

Why SQLite:

- **Zero external dependencies.** No Redis, no PostgreSQL, no cloud services to set up.
- **ACID transactions.** Atomic writes, no partial state.
- **WAL mode.** Concurrent reads during writes (CLI queries while hooks are writing).
- **Portable.** The entire governance state is a single file.

The database is configured with:

```sql
PRAGMA journal_mode=WAL;
PRAGMA busy_timeout=5000;
PRAGMA foreign_keys=ON;
PRAGMA synchronous=FULL;
```

## Technology stack

| Layer             | Choice                           | Rationale                                                               |
| ----------------- | -------------------------------- | ----------------------------------------------------------------------- |
| Language          | TypeScript (strict mode, ES2022) | Type safety, Claude Code ecosystem compatibility, rich tooling.         |
| Runtime           | Node.js 18+                      | ESM support, stable async I/O.                                          |
| CLI framework     | Commander.js                     | Mature, declarative command definitions.                                |
| Schema validation | Zod                              | Runtime type validation for all external input.                         |
| Database          | SQLite via better-sqlite3        | Synchronous bindings, excellent performance, zero setup.                |
| MCP SDK           | @modelcontextprotocol/sdk        | Official Anthropic SDK for Model Context Protocol.                      |
| Glob matching     | picomatch                        | Fast, gitignore-compatible pattern matching.                            |
| File watching     | chokidar                         | Cross-platform filesystem observation.                                  |
| Telemetry         | @opentelemetry/\*                | Industry-standard observability instrumentation.                        |
| NER               | compromise                       | NER-based PII redaction for person names, locations, and organizations. |
| LLM observability | langfuse                         | Session traces, agent spans, and generation events for LLM monitoring.  |
| IDs               | ULID                             | Sortable, unique, no coordination required.                             |
