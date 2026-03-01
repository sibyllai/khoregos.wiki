Khoregos is developed in phases, each delivering standalone value. Phases 1 through 4 are complete. This page describes the current state and what comes next.

---

## Current state (v0.7.0)

| Capability | Phase | Status |
|------------|-------|--------|
| Audit trail with HMAC chain. | 1 | Complete. |
| Session persistence and resumption. | 1 | Complete. |
| Agent boundary enforcement (advisory mode). | 1 | Complete. |
| File locking for multi-agent coordination. | 1 | Complete. |
| Sensitive file detection (gate annotations). | 2 | Complete. |
| Severity classification (info/warning/critical). | 2 | Complete. |
| MCP server with governance tools. | 2 | Complete. |
| Claude Code hook integration (all four hooks). | 2 | Complete. |
| Agent identity correlation. | 2 | Complete. |
| Audit export (JSON, CSV). | 2 | Complete. |
| Audit verification (HMAC chain walk). | 2 | Complete. |
| Audit pruning with retention policy. | 2 | Complete. |
| OpenTelemetry traces and metrics. | 3 | Complete. |
| Prometheus metrics endpoint. | 3 | Complete. |
| Webhook dispatcher with HMAC signing and retries. | 3 | Complete. |
| Correlation IDs (trace_id). | 3 | Complete. |
| Tool duration tracking. | 3 | Complete. |
| Audit report generation (`k6s audit report`). | 4 | Complete. |
| Dependency change detection (supply chain visibility). | 4 | Complete. |
| Agent resource limits (`max_tool_calls_per_session`). | 4 | Complete. |
| Strict boundary enforcement (git-backed revert). | 4 | Complete. |
| Symlink exfiltration and path traversal hardening. | 4 | Complete. |
| Plugin architecture (ESM module extensibility). | 4 | Complete. |
| Security hardening (SQL injection, input validation, permissions). | 1-4 | Complete. |

---

## Phase 5: Compliance readiness

**Goal:** Provide out-of-the-box compliance tooling for common enterprise requirements.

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

## Compliance coverage

| Compliance area | Delivered (v0.7.0) | Phase 5 | Phase 6 |
|-----------------|--------------------|---------|---------|
| Change management. | Audit reports, strict enforcement, plugin hooks. | Standards-mapped reports. | Role-based approvals. |
| Supply chain security. | Dependency tracking. | — | Multi-project visibility. |
| Audit integrity. | HMAC chain, verification. | External timestamping. | — |
| Data classification. | — | Classification tags. | — |
| Access control. | Agent boundaries, resource limits. | — | RBAC, SSO. |
| Compliance reporting. | Audit report generation. | SOC 2 / ISO 27001 templates. | — |
| Data retention. | Manual pruning with retention policy. | Automated enforcement. | — |
| Extensibility. | Plugin system, webhooks. | Compliance plugins. | PostgreSQL backend. |

---

## What is intentionally excluded

These are conscious non-goals:

- **Custom orchestration.** Native Agent Teams handles multi-agent coordination. Khoregos does not replace it.
- **Multi-LLM support.** Khoregos is Claude Code-specific. This is a feature, not a limitation.
- **Visual agent builder.** No drag-and-drop. CLI-first for power users.
- **Real-time collaboration.** Not Google Docs for agents. One session at a time per project (multi-developer support adds awareness, not real-time shared editing).
- **Automated code review.** That is a different product category.
- **Cost/token tracking.** Removed as a core feature. Anthropic's dashboard is the authoritative source for API billing. Session-level attribution provides sufficient visibility for governance purposes.
