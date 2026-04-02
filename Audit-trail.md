The audit trail is the foundation of Khoregos governance. Every significant action -- file modifications, agent lifecycle events, boundary violations, gate triggers, lock operations, context saves -- is recorded as an immutable, HMAC-signed event in an append-only log.

Without a reliable record of what happened, governance is theater. The audit trail makes it substance.

---

## Why an audit trail matters

In traditional development, git history provides a reasonable record: who committed what, and when. But AI agents complicate this picture:

- **Multiple agents modify files simultaneously.** A single commit may contain work from three different agents. Git cannot attribute changes at the agent level.
- **Side effects are invisible.** An agent might modify a security file as a side effect of a larger task. Without event-level logging, this goes unnoticed until a security review.
- **Decisions evaporate.** An agent might choose one architecture over another for good reasons. Without context capture, those reasons are lost when the session ends.
- **Compliance requires evidence.** SOC 2, ISO 27001, and GDPR all require demonstrable audit trails for system changes.

Khoregos solves this by recording every action as a structured, signed event -- not as a side effect of git, but as a first-class governance artifact.

---

## Event structure

Each audit event contains the following fields:

| Field | Type | Description |
|-------|------|-------------|
| `id` | string (ULID) | Unique, sortable event identifier. |
| `sequence` | integer | Monotonically increasing counter, scoped to the session. Detects gaps. |
| `session_id` | string | Which session this event belongs to. |
| `agent_id` | string or null | Which agent performed the action. Null for system events. |
| `timestamp` | ISO 8601 | UTC wall clock time. |
| `event_type` | string | Categorical type (see below). |
| `action` | string | Human-readable description of what happened. |
| `details` | JSON object | Structured payload with event-specific data. |
| `files_affected` | JSON array | List of file paths touched by this action. |
| `gate_id` | string or null | If this event triggered or resolved a gate. |
| `hmac` | string | HMAC-SHA256 signature for tamper evidence. |
| `severity` | string | `info`, `warning`, or `critical`. |

## Event types

| Type | When it fires | Source |
|------|--------------|--------|
| `session_start` | `k6s team start`. | CLI. |
| `session_complete` | `k6s team stop` or `session-stop` hook. | CLI / hook. |
| `agent_spawn` | A new teammate agent starts. | `subagent-start` hook. |
| `agent_complete` | A teammate agent finishes. | `subagent-stop` hook. |
| `tool_use` | Any Claude Code tool invocation. | `post-tool-use` hook. |
| `file_create` | Agent creates a file (via MCP). | MCP tool. |
| `file_modify` | Agent modifies a file (via MCP). | MCP tool. |
| `file_delete` | Agent deletes a file (via MCP). | MCP tool. |
| `task_create` | Agent creates a task (via MCP). | MCP tool. |
| `task_update` | Agent updates task progress (via MCP). | MCP tool. |
| `task_complete` | Agent marks a task complete (via MCP). | MCP tool. |
| `dependency_added` | A new dependency was added to `package.json`. | Hook. |
| `dependency_removed` | A dependency was removed from `package.json`. | Hook. |
| `dependency_updated` | A dependency version was changed in `package.json`. | Hook. |
| `gate_triggered` | A file change matches a gate rule. | Hook / watcher. |
| `boundary_violation` | An agent accesses a file outside its allowed boundaries. | Enforcer / MCP. |
| `lock_acquired` | An agent acquires a file lock. | MCP tool. |
| `lock_released` | An agent releases a file lock. | MCP tool. |
| `context_saved` | An agent saves persistent context. | MCP tool. |
| `log` | Generic agent-submitted log entry. | MCP tool. |
| `system` | Internal system events. | Engine. |

## Severity classification

Every event is classified with a severity level:

### Critical

- Any **boundary violation**.
- File operations touching `.env*`, `**/auth/**`, `**/security/**`, `**/*.pem`, `**/*.key`.

### Warning

- File operations touching dependency files (`package.json`, `requirements.txt`, `go.mod`, `Cargo.toml`, `**/pom.xml`, and their lockfiles).
- Bash commands containing `rm`, `kill`, `chmod`, `chown`, `curl`, or `wget`.

### Info

- Everything else.

Classification is rule-based and implemented in `src/engine/severity.ts`. The rules use picomatch glob patterns for file matching and regex patterns for Bash command analysis.

---

## HMAC chain

The audit trail is cryptographically signed using an HMAC-SHA256 hash chain. This provides tamper evidence: if any event is modified, inserted, or deleted after the fact, the chain breaks.

### How it works

1. **Key generation.** At `k6s init`, a 256-bit random signing key is generated and stored in `.khoregos/signing.key` (hex-encoded, file permissions `0o600`). This file should be gitignored.

2. **Genesis value.** The first event in a session chains from a well-known genesis value: `k6s:genesis:{sessionId}`.

3. **Chain computation.** For each subsequent event:
   ```
   hmac = HMAC-SHA256(key, previousHmac + canonicalize(event))
   ```
   Where `canonicalize()` is `JSON.stringify` with sorted keys, excluding the `hmac` field itself.

4. **Verification.** `k6s audit verify` walks the chain in sequence order and recomputes every HMAC. It reports:
   - **Gaps:** Missing sequence numbers (events were deleted).
   - **Missing HMACs:** Events that were logged without a signature.
   - **Mismatches:** Events where the stored HMAC does not match the computed value (tampering detected).
   - **Valid:** Events where the chain is intact.

### Verification example

```bash
$ k6s audit verify --session 01JABCDEF123456789

Audit chain verification for session 01JABCDEF123456789
  Total events: 147
  Valid: 147
  Gaps: 0
  Missing HMACs: 0
  Mismatches: 0
  Result: CHAIN INTACT
```

JSON verification output for CI:

```bash
k6s audit verify --json --exit-code
k6s audit verify --from-export .governance/sessions/01JAB.../ --json --exit-code
```

When `--json` is active, verification emits a structured integrity summary (`result`, `gaps`, `missing_hmacs`, `mismatches`, `errors`) and exits with status `1` when `--exit-code` is provided and integrity fails.

---

## Querying the audit trail

### By severity

```bash
# Show only critical events (security-sensitive file changes, boundary violations).
k6s audit show --severity critical

# Show warnings and above.
k6s audit show --severity warning

# Structured output for scripts.
k6s audit show --severity critical --json
```

### By agent

```bash
# Show what a specific agent did.
k6s audit show --agent frontend-dev
```

### By event type

```bash
# Show only tool invocations.
k6s audit show --type tool_use

# Show only boundary violations.
k6s audit show --type boundary_violation
```

### By time range

```bash
# Events since a specific date.
k6s audit show --since 2026-02-20
```

### By trace ID

Each session gets a unique trace ID for correlation with external observability systems.

```bash
k6s audit show --trace-id abc123-def456
```

### Combined filters

Filters can be combined:

```bash
k6s audit show --severity critical --agent backend-dev --since 2026-02-20
```

---

## Exporting

### JSON export

```bash
k6s audit export --format json --output audit-report.json
```

Produces a JSON array of all audit events with full details, suitable for ingestion into SIEM systems, data warehouses, or compliance review tools.

For machine-readable event queries without writing a file:

```bash
k6s audit show --json --limit 200
```

### CSV export

```bash
k6s audit export --format csv --output audit-report.csv
```

Produces a flat CSV file for spreadsheet analysis.

---

## Audit report

The `k6s audit report` command generates a structured Markdown document from a session's audit data. This is the artifact that gets attached to a pull request or handed to a compliance reviewer.

```bash
# Print to stdout.
k6s audit report --session latest

# Write to a file.
k6s audit report --session latest --output report.md
```

The report includes:

- **Session summary.** Operator, hostname, git branch and SHA, duration, trace ID, and k6s version. The session objective is included in the `session_start` event action text.
- **Compliance mapping** (when `--standard soc2` or `--standard iso27001` is specified). Maps observed events to SOC 2 Trust Services Criteria or ISO 27001 Annex A controls, with counts and evidence. Unmapped event types are listed for transparency.
- **Agents.** Names, roles, states, and spawn times.
- **Audit chain integrity.** Result of an HMAC chain verification (valid/invalid, events checked, errors).
- **Event timeline.** Full chronological table of all audit events with agent, severity, and type.
- **Data classification summary** (when classifications are configured). Event counts and unique files per classification level, with per-level file listings.
- **Files modified.** Deduplicated, sorted list of all file paths affected during the session.
- **Sensitive file annotations.** Gate-triggered events requiring human review.
- **Boundary violations.** Table of path violations with agent, type, and enforcement action.
- **Event summary.** Breakdowns by event type and severity.

Table cell values are escaped to prevent Markdown injection from stored data (pipes and HTML angle brackets are sanitized).

---

## Retention and pruning

Audit events and completed sessions are retained according to separate settings in `k6s.yaml`:

- `session.audit_retention_days` (default: 365) controls how long audit events are kept.
- `session.session_retention_days` (default: 365) controls how long completed sessions and their associated records are kept.

**Automatic pruning** runs on every `k6s team start`. Both events and sessions older than their respective retention windows are deleted. When records are pruned, a `system` audit event is logged with the counts.

**Manual pruning** via `k6s audit prune`. With no flags, both events and sessions are pruned using retention settings. Use `--before <date>` to prune only events, or `--sessions-before <date>` to prune only sessions.

**Dry run** via `k6s audit prune --dry-run` to see what would be deleted.

Session pruning cascade-deletes all associated records (audit events, agents, boundary violations, file locks, context entries) in a single transaction. Active sessions are never pruned regardless of age.

Pruning does not break the HMAC chain for remaining events because each session has its own chain rooted in its genesis value.

---

## Git export

The audit trail lives in SQLite at runtime, but `k6s export` extracts a session's governance data into structured, diffable files that can be committed to the repository alongside the code they govern.

```bash
k6s export --session latest --format git --output .governance/
```

This creates `session.json`, `audit-trail.json`, `agents.json`, `violations.json`, `context.json`, `config-snapshot.yaml`, and `report.md` under `.governance/sessions/<session-id>/`. A top-level `README.md` indexes all exported sessions.

### Why export

- **Collaboration.** Governance data from one developer's sessions is invisible to others when it lives only in a local SQLite file. Committed exports make it visible in git diffs and PR reviews.
- **Archival.** Governance records travel with the code. When the repository is archived, the governance evidence is preserved.
- **CI verification.** Exported data can be verified in CI without the local database. See below.

### `.governance/` vs `.khoregos/`

- `.governance/` is the exported record. Commit it to the repository.
- `.khoregos/` is the live runtime state (SQLite database, signing key, daemon state). Commit it to the repository. It has its own internal .gitignore that ensures the signing key is never be committed, as it never should — it is a secret.

### Verifying from exported data

Attested verification reads the pre-computed chain integrity from `session.json`. No signing key required:

```bash
k6s audit verify --from-export .governance/sessions/01JAB.../ --exit-code
```

Strict verification re-computes the full HMAC chain from the raw events. Requires the signing key as a CI secret:

```bash
k6s audit verify --from-export .governance/sessions/01JAB.../ --strict --exit-code
# Key provided via K6S_SIGNING_KEY environment variable or --signing-key <path>.
```

---

## Use cases

### Post-incident investigation

After a production issue, filter by critical events to find what security-sensitive changes were made:

```bash
k6s audit show --severity critical --since 2026-02-15
```

### Compliance evidence

Export the full audit trail for a compliance review period:

```bash
k6s audit export --format json --output q1-2026-audit.json
```

### PR review augmentation

Before merging a PR that was developed with AI agents, export the governance record and commit it:

```bash
k6s export --session latest --format git --output .governance/
git add .governance/
```

Reviewers can read `.governance/sessions/<id>/report.md` directly in the PR diff. CI can verify the chain from the export:

```bash
k6s audit verify --from-export .governance/sessions/01JAB.../ --exit-code
