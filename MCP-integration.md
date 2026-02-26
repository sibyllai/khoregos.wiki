Khoregos exposes governance capabilities to Claude Code agents through the [Model Context Protocol](https://modelcontextprotocol.io/) (MCP). This is the cooperative integration channel: agents that follow the governance instructions in `CLAUDE.md` interact with Khoregos through these tools.

---

## How it works

When `k6s team start` runs, it registers a Khoregos MCP server in the project's Claude Code configuration (`.claude/settings.json` and `.mcp.json`). Claude Code automatically connects to this server and makes its tools available to all agents in the session.

The MCP server runs as a subprocess of Claude Code, communicating over stdio. It has direct access to the SQLite database, the signing key, and the session configuration.

### Registration

```json
{
  "mcpServers": {
    "khoregos": {
      "command": "/path/to/k6s",
      "args": ["mcp", "serve", "--project-root", "/path/to/project"]
    }
  }
}
```

---

## Tools

### `k6s_log`

Log an action to the audit trail.

**When to use:** Before and after significant actions -- creating files, making architectural decisions, completing tasks.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `action` | string | Yes | Human-readable description of the action. Max 500 characters. |
| `event_type` | string | No | One of: `log`, `file_create`, `file_modify`, `file_delete`, `task_create`, `task_update`, `task_complete`. Defaults to `log`. |
| `agent_name` | string | No | Name of the agent performing the action. |
| `details` | object | No | Additional structured data. Max 32 KB. |
| `files` | string[] | No | List of affected file paths. Max 100 entries. |

**Returns:**

```json
{ "status": "logged", "event_id": "01JAB...", "sequence": 42 }
```

**Example usage by an agent:**

```
k6s_log(
  action="Created OAuth2 provider configuration",
  event_type="file_create",
  agent_name="auth-dev",
  files=["src/auth/provider.ts", "src/auth/config.ts"]
)
```

### `k6s_save_context`

Save persistent context that survives session restarts.

**When to use:** After making important decisions, completing milestones, or before ending a session. This is how agents create continuity for future sessions.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `key` | string | Yes | Unique key for this context entry. Max 500 characters. |
| `value` | string | Yes | Value to save. Max 64 KB. |
| `agent_name` | string | No | Name of the agent saving context. |

**Returns:**

```json
{ "status": "saved", "key": "auth-strategy", "updated_at": "2026-02-20T14:30:00Z" }
```

### `k6s_load_context`

Load previously saved context.

**When to use:** At session start to restore previous state, or mid-session to retrieve decisions made earlier.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `key` | string | Yes | Key of the context entry to load. |

**Returns:**

```json
{ "status": "found", "key": "auth-strategy", "value": "Chose OAuth2 with PKCE...", "updated_at": "2026-02-20T14:30:00Z" }
```

Or if not found:

```json
{ "status": "not_found", "key": "auth-strategy" }
```

### `k6s_acquire_lock`

Acquire an exclusive lock on a file to prevent multi-agent edit conflicts.

**When to use:** Before modifying any file that other agents might also be editing. Hold the lock for the duration of the modification, then release it.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `path` | string | Yes | Path to the file to lock. Max 1000 characters. |
| `agent_name` | string | Yes | Name of the agent requesting the lock. Max 200 characters. |
| `duration_seconds` | number | No | Lock duration in seconds. Default: 300 (5 minutes). Max: 3600. |

**Returns (success):**

```json
{ "success": true, "path": "src/shared/types.ts", "holder": "01JAB..." }
```

**Returns (already locked):**

```json
{ "success": false, "reason": "File is locked by another agent", "holder": "backend-dev" }
```

**Returns (boundary violation):**

```json
{ "success": false, "reason": "Boundary violation: Path matches forbidden pattern: .env*" }
```

Boundary checks are performed before lock acquisition. If the path is outside the agent's allowed boundaries, the lock is denied and a violation is logged.

### `k6s_release_lock`

Release a previously acquired file lock.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `path` | string | Yes | Path to the file to unlock. |
| `agent_name` | string | Yes | Name of the agent releasing the lock. |

**Returns:**

```json
{ "success": true, "path": "src/shared/types.ts" }
```

### `k6s_get_boundaries`

Get the boundary rules for a specific agent.

**When to use:** At the start of a session, to understand which parts of the codebase the agent is allowed to modify.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `agent_name` | string | Yes | Name of the agent. |

**Returns:**

```json
{
  "pattern": "frontend-*",
  "allowed_paths": ["src/frontend/**", "src/shared/**"],
  "forbidden_paths": [".env*", "src/backend/auth/**"],
  "enforcement": "advisory"
}
```

### `k6s_check_path`

Check if an agent is allowed to access a specific file path.

**When to use:** Before modifying a file when you are unsure whether it falls within your boundaries.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `path` | string | Yes | Path to check. |
| `agent_name` | string | Yes | Name of the agent. |

**Returns:**

```json
{ "path": "src/backend/auth/login.ts", "agent": "frontend-dev", "allowed": false, "reason": "Path matches forbidden pattern: src/backend/auth/**" }
```

### `k6s_task_update`

Update task state and progress.

**When to use:** When starting, completing, or making progress on a task.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `task_id` | string | Yes | Unique task identifier. Max 200 characters. |
| `status` | string | Yes | Task status: `pending`, `in_progress`, `completed`, `failed`. Max 100 characters. |
| `progress` | string | No | Progress description. Max 2000 characters. |
| `agent_name` | string | No | Name of the agent updating the task. |

**Returns:**

```json
{ "status": "updated", "task_id": "implement-oauth" }
```

---

## Resources

MCP resources provide read-only access to governance state.

### `k6s://session/current`

Current session metadata (ID, objective, state, operator, git context).

### `k6s://audit/recent`

The last 50 audit events for the current session.

### `k6s://boundaries/all`

All configured boundary rules from `k6s.yaml`.

---

## Input validation

All MCP tool inputs are validated with strict size limits to prevent abuse:

| Field | Maximum |
|-------|---------|
| `action` | 500 characters. |
| `key` | 500 characters. |
| `path` | 1,000 characters. |
| `agent_name` | 200 characters. |
| `task_id` | 200 characters. |
| `status` | 100 characters. |
| `progress` | 2,000 characters. |
| `value` | 64 KB. |
| `details` | 32 KB (serialized JSON). |
| `files` | 100 entries. |
| `duration_seconds` | 1 to 3,600. |

Inputs exceeding these limits return an error response without processing the request.

---

## Agent event types

Agents can only submit the following event types via `k6s_log`:

- `log`
- `file_create`
- `file_modify`
- `file_delete`
- `task_create`
- `task_update`
- `task_complete`

System event types (`session_start`, `tool_use`, `gate_triggered`, `boundary_violation`, etc.) are reserved for internal use. If an agent submits an unrecognized event type, it falls back to `log`.

This separation ensures that system-level events (which carry governance significance) cannot be spoofed by agents.
