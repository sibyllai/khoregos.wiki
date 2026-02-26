Khoregos is developed in phases, each delivering standalone value. Phases 1 through 3 are complete. This page describes what comes next.

---

## Current state (v0.5.0)

| Capability | Status |
|------------|--------|
| Audit trail with HMAC chain. | Complete. |
| Session persistence and resumption. | Complete. |
| Agent boundary enforcement (advisory mode). | Complete. |
| File locking for multi-agent coordination. | Complete. |
| Sensitive file detection (gate annotations). | Complete. |
| Severity classification (info/warning/critical). | Complete. |
| MCP server with governance tools. | Complete. |
| Claude Code hook integration (all four hooks). | Complete. |
| Agent identity correlation. | Complete. |
| Audit export (JSON, CSV). | Complete. |
| Audit verification (HMAC chain walk). | Complete. |
| Audit pruning with retention policy. | Complete. |
| OpenTelemetry traces and metrics. | Complete. |
| Prometheus metrics endpoint. | Complete. |
| Correlation IDs (trace_id). | Complete. |
| Tool duration tracking. | Complete. |
| Security hardening (SQL injection, input validation, permissions). | Complete. |

---

## Phase 4: Strict enforcement, plugins, and supply chain visibility

**Goal:** Move from advisory governance to hard enforcement. Make Khoregos extensible.

**Estimated timeline:** 3 weeks.

### Audit report generation

A new `k6s audit report` command that generates a structured Markdown report from a session's audit events:

- Timeline of all events.
- Agents involved and their roles.
- Files modified (with severity annotations).
- Gate-triggered events requiring review.
- Boundary violations.

This is the artifact that gets attached to a pull request or handed to a compliance reviewer.

### Dependency change detection

Semantic detection of package additions, removals, and updates:

- When `package.json` or `package-lock.json` changes, Khoregos diffs before/after to extract specific package changes.
- New event types: `dependency_added`, `dependency_removed`, `dependency_updated`.
- Each event includes the package name and version.

This is the foundation for supply chain security visibility.

### Strict boundary enforcement

When `enforcement: strict` is set in `k6s.yaml`:

- The `post-tool-use` hook checks whether file modifications are within the agent's allowed boundaries.
- If a violation is detected, the file change is reverted via `git checkout -- <file>`.
- The original content is preserved in the audit event details.
- A `boundary_violation` event is logged with `enforcement_action: "reverted"`.

Strict mode requires the project to be a git repository.

### Plugin architecture

An extensibility system that lets organizations add custom governance logic:

- A plugin is a Node.js ESM module that exports hook functions.
- Available hooks: `onAuditEvent`, `onGateTrigger`, `onBoundaryCheck`, `onSessionStart`, `onSessionStop`, `onToolUse`.
- Plugins are declared in `k6s.yaml` and loaded at session start.
- A plugin SDK package (`@khoregos/plugin-sdk`) provides TypeScript types and a test harness.
- Built-in plugins: the existing severity classification rules extracted into a configurable plugin.

### Agent-specific resource limits

Per-agent enforcement of resource consumption:

- `max_tool_calls_per_session` in boundary configuration.
- When exceeded, MCP tools return a warning and an audit event is logged.

---

## Phase 5: Compliance readiness

**Goal:** Provide out-of-the-box compliance tooling for common enterprise requirements.

**Estimated timeline:** 3-4 weeks.

### Audit report templates

Extend `k6s audit report` with `--standard <name>`:

- `soc2`: Maps audit events to SOC 2 Trust Services Criteria.
- `iso27001`: Maps to ISO 27001 Annex A controls.
- `generic`: Default format.

These are Markdown templates populated with audit data. Low effort, high perceived value for compliance teams.

### Automated retention enforcement

Extend audit pruning to run automatically on a configurable schedule. Add separate `session_retention_days` alongside `audit_retention_days`. Log a system event when pruning occurs.

Relevant for GDPR Article 5(1)(e) storage limitation requirements.

### Session objective in audit trail

The session objective (e.g., "Implement user auth with OAuth2") should appear as the first audit event's action text. Currently stored in the sessions table but not in the event stream.

Required for EU AI Act Article 12 (record-keeping of AI system activities and their purposes).

### External timestamping

Optionally submit audit chain anchors (hash of the last N events) to an external timestamping authority (RFC 3161):

- Provides non-repudiation: proof that the audit trail existed at a certain time.
- Only needed for regulated industries (finance, healthcare, legal).
- Off by default.

### Data classification tagging

Allow files and directories to be tagged with classification levels in `k6s.yaml`: `public`, `internal`, `confidential`, `restricted`.

- Audit events inherit the classification of the files they affect.
- Gate rules can reference classification: "require review for any write to `restricted` files."

### Compliance checkpoint events

A `k6s compliance checkpoint` command that generates a point-in-time attestation: audit chain intact, gates resolved, no unreviewed violations. Useful for periodic compliance review.

---

## Phase 6: Enterprise foundations

**Goal:** Multi-developer support, centralized management, and access control.

**Estimated timeline:** 4+ weeks.

### JSON output for CI/CD

`--json` flag on all CLI commands for machine-readable output. Enables:

- CI/CD pipelines querying governance state before merge.
- `k6s audit verify --exit-code` returning non-zero if the chain is broken.

### Git export of governance state

`k6s export --session <id> --format git` exports audit trail, context, and config as structured files committable to git. The simplest possible multi-developer feature: share governance data via the same repository.

### Multi-developer session awareness

- Track which developer (operator) owns which session.
- `k6s session list` shows all sessions across developers.
- Conflict detection when two developers start sessions on the same project.
- Git-merge-safe state: `.khoregos/` contents designed to avoid merge conflicts.

### PostgreSQL backend

Abstract the storage layer behind an interface:

- Add a PostgreSQL adapter for centralized, queryable governance data.
- Config: `storage.backend: sqlite | postgresql`.
- Migration tooling: `k6s admin migrate --from sqlite --to postgresql`.

### RBAC for gate approvals

Role-based access control for governance operations:

- Roles: `admin` (all permissions), `operator` (approve gates, view audit), `viewer` (read-only).
- Gate rules can specify `required_approver_role: admin`.
- Local implementation: roles mapped to OS usernames.
- Enterprise: roles mapped to SSO groups.

### SSO integration (OIDC)

For the dashboard and API:

- Authenticate via OIDC provider.
- Map OIDC groups to Khoregos roles.
- Session tokens stored in `.khoregos/auth/` (gitignored).

---

## Compliance coverage by phase

| Compliance area | Phase 4 | Phase 5 | Phase 6 |
|----------------|---------|---------|---------|
| Change management. | Strict enforcement, audit reports. | Standards-mapped reports. | Role-based approvals. |
| Supply chain security. | Dependency tracking. | — | Multi-project visibility. |
| Audit integrity. | — | External timestamping. | — |
| Data classification. | — | Classification tags. | — |
| Access control. | — | — | RBAC, SSO. |
| Compliance reporting. | Audit report generation. | SOC 2 / ISO 27001 templates. | — |
| Data retention. | — | Automated enforcement. | — |
| Extensibility. | Plugin system. | Compliance plugins. | PostgreSQL backend. |

---

## What is intentionally excluded

These are conscious non-goals:

- **Custom orchestration.** Native Agent Teams handles multi-agent coordination. Khoregos does not replace it.
- **Multi-LLM support.** Khoregos is Claude Code-specific. This is a feature, not a limitation.
- **Visual agent builder.** No drag-and-drop. CLI-first for power users.
- **Real-time collaboration.** Not Google Docs for agents. One session at a time per project (multi-developer support adds awareness, not real-time shared editing).
- **Automated code review.** That is a different product category.
- **Cost/token tracking.** Removed as a core feature. Anthropic's dashboard is the authoritative source for API billing. Session-level attribution provides sufficient visibility for governance purposes.
