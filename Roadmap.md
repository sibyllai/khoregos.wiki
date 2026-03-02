Khoregos is developed in phases, each delivering standalone value. Phases 1 through 5 are complete. This page describes the current state and what comes next.

---

## Current state (v0.8.0)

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
| SOC 2 and ISO 27001 compliance report templates. | 5 | Complete. |
| Automated session and audit retention enforcement. | 5 | Complete. |
| Session objective in audit trail. | 5 | Complete. |
| RFC 3161 external timestamping with strict OpenSSL verification. | 5 | Complete. |
| Data classification tagging (`public`/`internal`/`confidential`/`restricted`). | 5 | Complete. |
| Compliance checkpoint attestation (`k6s compliance checkpoint`). | 5 | Complete. |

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

| Compliance area | Delivered | Phase 6 |
|-----------------|-----------|---------|
| Change management. | Audit reports, strict enforcement, plugin hooks, SOC 2 and ISO 27001 templates. | Role-based approvals. |
| Supply chain security. | Dependency tracking. | Multi-project visibility. |
| Audit integrity. | HMAC chain, verification, RFC 3161 external timestamping. | — |
| Data classification. | File-level classification tags with audit event tagging. | — |
| Access control. | Agent boundaries, resource limits. | RBAC, SSO. |
| Compliance reporting. | Audit reports, compliance mapping templates, compliance checkpoint attestation. | — |
| Data retention. | Automated retention enforcement for events and sessions. | — |
| Extensibility. | Plugin system, webhooks. | PostgreSQL backend. |

---

## What is intentionally excluded

These are conscious non-goals:

- **Custom orchestration.** Native Agent Teams handles multi-agent coordination. Khoregos does not replace it.
- **Multi-LLM support.** Khoregos is Claude Code-specific. This is a feature for now, not a limitation.
- **Cost/token tracking.** Removed as a core feature. Anthropic's dashboard is the authoritative source for API billing. Session-level attribution provides sufficient visibility for governance purposes.
