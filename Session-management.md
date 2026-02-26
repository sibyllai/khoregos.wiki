A session is the unit of governed work in Khoregos. It represents a continuous period of AI-assisted development with a specific objective, a set of agents, and a full audit trail.

---

## Why sessions matter

Native Claude Code Agent Teams are ephemeral. When the terminal closes, the agents' context is gone. Tomorrow, a new session starts from zero -- the agent has no memory of what was built yesterday, what decisions were made, or what trade-offs were chosen.

This is fine for throwaway experiments. It is unacceptable for production development that spans days or weeks.

Khoregos sessions provide:

- **Persistence.** The objective, context snapshots, and agent state survive across restarts.
- **Resumption.** `k6s team resume` injects previous context into `CLAUDE.md` so agents pick up where they left off.
- **Attribution.** Every session records who started it (operator), from which machine (hostname), on which branch (git context).
- **Lineage.** Resumed sessions link to their parent, creating a chain of work.

---

## Session lifecycle

```
 CREATED ──► ACTIVE ──► COMPLETED
                │
                └──► PAUSED ──► ACTIVE (resumed)
                        │
                        └──► COMPLETED
```

| State | Meaning |
|-------|---------|
| `created` | Session record exists but agents have not started. |
| `active` | Agents are working. Daemon state file exists. |
| `paused` | Session was stopped with `k6s team stop`. Can be resumed. |
| `completed` | Session finished. Cannot be resumed (but can be viewed). |
| `failed` | Session ended due to an error. |

---

## Session record

Each session stores the following metadata:

| Field | Description |
|-------|-------------|
| `id` | ULID. Unique, sortable. |
| `objective` | What the team was asked to do (the argument to `k6s team start`). |
| `state` | Current lifecycle state. |
| `started_at` | ISO 8601 timestamp (UTC). |
| `ended_at` | When the session completed or was paused. |
| `parent_session_id` | If this session was resumed from another, the parent's ID. |
| `config_snapshot` | Sanitized copy of `k6s.yaml` at session start (webhook secrets redacted). |
| `context_summary` | Markdown summary generated for session resumption. |
| `total_cost_usd` | Cumulative cost estimate (populated when cost tracking is enabled). |
| `total_input_tokens` | Cumulative input tokens. |
| `total_output_tokens` | Cumulative output tokens. |
| `operator` | The OS username of the human who started the session. |
| `hostname` | The machine name. |
| `k6s_version` | Khoregos version at session start. |
| `claude_code_version` | Claude Code version (best effort). |
| `git_branch` | Git branch at session start. |
| `git_sha` | Git commit SHA at session start. |
| `git_dirty` | Whether the working tree had uncommitted changes. |
| `trace_id` | UUID for correlating audit events with external observability systems. |
| `metadata` | Arbitrary JSON for future extensibility. |

---

## Starting a session

```bash
k6s team start "implement user authentication with OAuth2"
```

This triggers the following sequence:

1. **Check for existing session.** If a daemon state file exists, another session is already active. The command fails.
2. **Create session record.** Captures operator, hostname, git context, trace ID, and config snapshot.
3. **Create daemon state.** An atomic file (`.khoregos/daemon.state`) created with `O_EXCL` to prevent TOCTOU races.
4. **Inject CLAUDE.md.** Governance instructions appended to `.claude/CLAUDE.md`.
5. **Register MCP server.** Added to `.claude/settings.json` and `.mcp.json`.
6. **Register hooks.** Claude Code hooks registered in `.claude/settings.json`.
7. **Log `session_start`.** First audit event, HMAC-signed.
8. **Auto-prune.** Old audit events purged per retention policy.

---

## Stopping a session

```bash
k6s team stop
```

1. **Log `session_complete`.** Final audit event.
2. **Mark session completed.** State updated in database.
3. **Remove daemon state.** `.khoregos/daemon.state` deleted.

The CLAUDE.md governance section, MCP registration, and hooks remain in place until the next `k6s team start` overwrites them. This is intentional -- it avoids disrupting an active Claude Code process.

### Automatic stop on Claude exit

By default, when a Claude Code session ends -- whether the user exits normally or the process is killed -- the `Stop` hook fires and Khoregos automatically completes the k6s session. This is equivalent to running `k6s team stop` and means the session is fully cleaned up without any manual step.

This behavior is controlled by the `end_on_claude_exit` option in `k6s.yaml`:

```yaml
session:
  end_on_claude_exit: true   # default
```

When set to `false`, Khoregos logs the Claude exit event but keeps the k6s session active. The daemon state file is preserved and the session remains in the `active` state. This is useful when you want to run multiple Claude Code invocations within a single governed session without resuming each time. You must then run `k6s team stop` explicitly to end the session.

---

## Resuming a session

```bash
# Resume the most recent session.
k6s team resume

# Resume a specific session by ID.
k6s team resume 01JABCDEF123456789
```

Resumption creates a **new session** linked to the parent:

1. **Load parent context.** All context entries saved by agents during the parent session are collected.
2. **Generate context summary.** A Markdown summary of the parent session (objective, context entries, key decisions) is created.
3. **Create new session.** The new session's `parent_session_id` points to the parent.
4. **Inject context into CLAUDE.md.** The context summary is included in the governance section so agents can read it immediately.
5. **Start governance.** Same setup as `k6s team start`.

This means agents get continuity without Khoregos needing to restore full context windows (which is impossible given the ephemeral nature of Agent Teams).

---

## Persistent context

Agents can save key-value context entries during a session using the `k6s_save_context` MCP tool. These entries survive the session and are available for resumption.

### What to save

The governance instructions in `CLAUDE.md` tell agents to save context when:

- Making important architectural decisions (save the rationale).
- Completing major milestones (save a summary).
- Before ending a session (save current state and next steps).

### How context flows

```
Session 1:
  Agent saves: k6s_save_context(key="auth-strategy", value="Chose OAuth2 with PKCE...")
  Agent saves: k6s_save_context(key="next-steps", value="Need to implement token refresh...")

k6s team stop
k6s team resume

Session 2:
  CLAUDE.md includes:
    "Previous Session Context:
     - auth-strategy: Chose OAuth2 with PKCE...
     - next-steps: Need to implement token refresh..."
  Agent loads: k6s_load_context(key="auth-strategy")
```

### Querying context

```bash
# View all context entries for a session.
k6s session context <session-id>
```

---

## Browsing sessions

### List all sessions

```bash
k6s session list
```

Shows a table with session ID, objective, state, start time, duration, and operator.

### Show session details

```bash
k6s session show <session-id>
```

Displays full session metadata including git context, agent count, event count, and trace ID.

### Show the most recent session

```bash
k6s session latest
```

### Delete a session

```bash
k6s session delete <session-id>
```

Removes the session record and associated data. Use with caution -- this deletes the audit trail for that session.

---

## Session history

```bash
k6s team history
```

Lists past sessions with their objectives, states, and durations. Useful for understanding the arc of work on a project.

---

## Agent registration

Agents are registered within sessions. When Claude Code spawns a teammate (triggering the `subagent-start` hook), Khoregos creates an agent record linked to the current session.

Each agent record contains:

| Field | Description |
|-------|-------------|
| `id` | ULID. |
| `session_id` | The session this agent belongs to. |
| `name` | Human-readable name (e.g., "frontend-dev"). |
| `role` | `"lead"` or `"teammate"`. |
| `specialization` | Optional specialization label. |
| `state` | `active`, `idle`, `completed`, or `failed`. |
| `spawned_at` | When the agent was created. |
| `boundary_config` | Snapshot of the agent's boundary rules. |
| `claude_session_id` | Claude Code's internal session ID, used for event correlation. |

Agent correlation is critical for audit attribution. The `post-tool-use` hook receives a `session_id` from Claude Code and maps it to the correct agent record. This is how Khoregos knows that "frontend-dev modified Login.tsx" rather than logging "unknown agent modified Login.tsx."
