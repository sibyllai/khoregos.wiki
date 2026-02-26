**Khoregos** (`k6s`) is an enterprise governance layer for Claude Code Agent Teams. It provides audit trails, session persistence, agent boundary enforcement, and compliance tooling for AI-assisted development.

AI coding agents can ship code faster than any team in history. Khoregos exists to make sure that speed doesn't come at the cost of accountability, security, or trust.

---

## Quick navigation

| Page | What you will find |
|------|--------------------|
| [Why governance matters](https://github.com/sibyllai/khoregos/wiki/Why-governance-matters) | The case for structured oversight in the age of AI coding. Start here if you need to understand the problem. |
| [Getting started](https://github.com/sibyllai/khoregos/wiki/Getting-started) | Install, initialize, and run your first governed session in under five minutes. |
| [Architecture](https://github.com/sibyllai/khoregos/wiki/Architecture) | System design, integration strategy, and how Khoregos connects to Claude Code without patching it. |
| [CLI reference](https://github.com/sibyllai/khoregos/wiki/CLI-reference) | Every command, subcommand, flag, and output format. |
| [Configuration](https://github.com/sibyllai/khoregos/wiki/Configuration) | Complete `k6s.yaml` reference with annotated examples for boundaries, gates, and observability. |
| [Session management](https://github.com/sibyllai/khoregos/wiki/Session-management) | Starting, stopping, resuming, and inspecting governed agent sessions. |
| [Audit trail](https://github.com/sibyllai/khoregos/wiki/Audit-trail) | How the append-only, HMAC-signed audit log works, and how to query, export, and verify it. |
| [Boundaries and enforcement](https://github.com/sibyllai/khoregos/wiki/Boundaries-and-enforcement) | Per-agent file access rules, advisory and strict modes, and violation tracking. |
| [MCP integration](https://github.com/sibyllai/khoregos/wiki/MCP-integration) | The governance tools and resources exposed to agents through the Model Context Protocol. |
| [Hooks and agent tracking](https://github.com/sibyllai/khoregos/wiki/Hooks-and-agent-tracking) | How Claude Code lifecycle hooks feed the audit trail and correlate agent identity. |
| [Observability](https://github.com/sibyllai/khoregos/wiki/Observability) | OpenTelemetry traces, Prometheus metrics, and webhook event dispatch. |
| [Security](https://github.com/sibyllai/khoregos/wiki/Security) | HMAC chain integrity, file permissions, input validation, and secrets handling. |
| [Roadmap](https://github.com/sibyllai/khoregos/wiki/Roadmap) | Upcoming phases: strict enforcement, plugins, compliance reporting, and enterprise features. |

---

## Version

This wiki documents Khoregos **v0.5.0**.

- **Runtime**: Node.js 18+.
- **Language**: TypeScript (strict mode, ESM).
- **Database**: SQLite via `better-sqlite3`.
- **License**: MIT.
