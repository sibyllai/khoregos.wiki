Khoregos is developed in phases, each delivering standalone value. Phases 1 through 6 are complete. This page describes the current state and what comes next.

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
| Claude Code plugin packaging (hooks, MCP, skill, slash commands). | 6 | Complete. |
| Marketplace manifest and plugin detection in `k6s init`. | 6 | Complete. |
| Conditional registration (skip hooks/MCP when plugin manages them). | 6 | Complete. |
| Plugin version sync automation (`npm version` lifecycle). | 6 | Complete. |

---

## Phase 7: CI/CD integration and developer experience

**Goal:** Make Khoregos output machine-readable for pipelines, exportable for collaboration, and fast to configure for common use cases.

- `--json` flag on all CLI commands that produce human-readable output.
- `--exit-code` flag on `audit verify` and `compliance checkpoint` for pipeline gating.
- `k6s export --session <id> --format git --output <dir>` for committing governance data alongside code.
- `k6s init --preset <name>` with built-in templates: `minimal`, `security-strict`, `compliance-soc2`, `compliance-iso27001`, `monorepo`, `microservices`.
- GitHub Actions and GitLab CI templates in `examples/ci/`.

---

## Phase 8: Distribution and ecosystem integration

**Goal:** Reduce installation friction to zero and integrate Khoregos into the security tooling ecosystem teams already use.

- **npm global package publishing.** Publish `@sibyllai/khoregos` to npm with automated releases via GitHub Actions.
- **PR/MR integration templates.** GitHub Actions and GitLab CI workflows that verify audit chains, run compliance checkpoints, and attach governance reports to PRs/MRs.
- **SAST webhook templates.** Documentation and example configurations for forwarding governance events to Checkmarx, Snyk, SonarQube, and Semgrep. Sample `k6s-plugin-checkmarx` plugin.

---

## Compliance coverage

| Compliance area | Delivered | Phase 7 | Phase 8 |
|-----------------|-----------|---------|---------|
| Change management. | Audit reports, strict enforcement, plugin hooks, SOC 2 and ISO 27001 templates. | CI/CD gating via `--exit-code`. | PR/MR integration templates. |
| Supply chain security. | Dependency tracking. | Git-exportable governance state. | SAST webhook templates. |
| Audit integrity. | HMAC chain, verification, RFC 3161 external timestamping. | Machine-readable verification output. | — |
| Data classification. | File-level classification tags with audit event tagging. | — | — |
| Access control. | Agent boundaries, resource limits. | — | — |
| Compliance reporting. | Audit reports, compliance mapping templates, compliance checkpoint attestation. | JSON output for SIEM ingestion. | — |
| Data retention. | Automated retention enforcement for events and sessions. | — | — |
| Extensibility. | Plugin system, webhooks. | Configuration presets. | npm global distribution. |
