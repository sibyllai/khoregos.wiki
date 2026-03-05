# Khoregos wiki

**Khoregos** (`k6s`) is an enterprise governance layer for Claude Code Agent Teams. It provides audit trails, session persistence, agent boundary enforcement, and compliance tooling for AI-assisted development.

AI coding agents can ship code faster than any team in history. Khoregos exists to make sure that speed doesn't come at the cost of accountability, security, or trust.

---

## Quick navigation

| Page                                                        | What you will find                                                                                           |
| ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| [Why governance matters](Why-governance-matters.md)         | The case for structured oversight in the age of AI coding. Start here if you need to understand the problem. |
| [Getting started](Getting-started.md)                       | Install, initialize, and run your first governed session in under five minutes.                              |
| [Architecture](Architecture.md)                             | System design, integration strategy, and how Khoregos connects to Claude Code without patching it.           |
| [CLI reference](CLI-reference.md)                           | Every command, subcommand, flag, and output format.                                                          |
| [Configuration](Configuration.md)                           | Complete `k6s.yaml` reference with annotated examples for boundaries, gates, and observability.              |
| [Audit trail](Audit-trail.md)                               | How the append-only, HMAC-signed audit log works, and how to query, export, and verify it.                   |
| [Boundaries and enforcement](Boundaries-and-enforcement.md) | Per-agent file access rules, advisory and strict modes, and violation tracking.                              |
| [Session management](Session-management.md)                 | Starting, stopping, resuming, and inspecting governed agent sessions.                                        |
| [MCP integration](MCP-integration.md)                       | The governance tools and resources exposed to agents through the Model Context Protocol.                     |
| [Hooks and agent tracking](Hooks-and-agent-tracking.md)     | How Claude Code lifecycle hooks feed the audit trail and correlate agent identity.                           |
| [Plugins](Plugins.md)                                       | Writing and registering governance plugins with lifecycle and event hooks.                                   |
| [Observability](Observability.md)                           | OpenTelemetry traces, Prometheus metrics, and webhook event dispatch.                                        |
| [Security](Security.md)                                     | HMAC chain integrity, file permissions, input validation, and secrets handling.                              |
| [Roadmap](Roadmap.md)                                       | Upcoming phases: distribution and ecosystem integration.                                                     |

---

## Version

This wiki documents Khoregos **v1.0.0**.

- **Runtime**: Node.js 18+.
- **Language**: TypeScript (strict mode, ESM).
- **Database**: SQLite via `better-sqlite3`.
- **License**: MIT.
