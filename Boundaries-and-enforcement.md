Agent boundaries are file-level access control rules that restrict which parts of the codebase each agent is allowed to modify. They are the mechanism that ensures specialization is enforced, not merely suggested.

---

## Why boundaries matter

When you tell an AI agent "you are a frontend developer, only modify frontend code," that instruction lives in the agent's prompt. It is advisory. The agent may follow it faithfully, or it may drift -- especially during complex, multi-step tasks where the distinction between frontend and backend blurs.

Prompt injection attacks can also cause agents to ignore their instructions entirely. A malicious payload in a file or message could instruct an agent to modify security-sensitive files it was never meant to touch.

Boundaries provide **system-level enforcement**. Regardless of what the agent's prompt says, Khoregos independently verifies every file modification against the configured rules and records violations.

---

## How boundaries are defined

Boundaries are defined in the `boundaries` section of `k6s.yaml`. Each rule has:

- A **pattern** that matches agent names.
- An **allowed_paths** list (if non-empty, the agent can only modify files matching these patterns).
- A **forbidden_paths** list (the agent can never modify files matching these patterns).
- An **enforcement** mode (`advisory` or `strict`).

```yaml
boundaries:
  - pattern: "frontend-*"
    allowed_paths:
      - "src/frontend/**"
      - "src/shared/**"
      - "tests/frontend/**"
    forbidden_paths:
      - ".env*"
      - "src/backend/auth/**"
    enforcement: advisory

  - pattern: "*"
    forbidden_paths:
      - ".env*"
      - "**/*.pem"
      - "**/*.key"
    enforcement: advisory
```

### Pattern matching

- Agent names are matched against the `pattern` field using picomatch (gitignore-style globs).
- `"frontend-*"` matches `frontend-dev`, `frontend-styles`, etc.
- `"*"` matches all agents (catch-all rule).
- The **first matching rule wins**. Place specific rules before catch-all rules.

### Path matching

- File paths are matched against `allowed_paths` and `forbidden_paths` using picomatch.
- Paths are resolved relative to the project root.
- Symlinks are resolved before matching.
- `**` matches any number of directories.
- `*` matches any characters within a single directory level.

### Precedence

Forbidden paths always take precedence over allowed paths. If a file matches both a forbidden pattern and an allowed pattern, it is forbidden.

---

## Enforcement modes

### Advisory mode (default)

When `enforcement: advisory`:

- The violation is **logged** as a `boundary_violation` audit event with severity `critical`.
- The violation is **recorded** in the `boundary_violations` table.
- The agent's action is **not blocked**. The file change proceeds.

Advisory mode is appropriate when you want visibility into boundary crossings without disrupting agent workflow. It is the default because it is non-destructive and provides immediate value.

### Strict mode

When `enforcement: strict`:

- The `post-tool-use` hook checks every file modification against the agent's boundary rules.
- If a violation is detected, the file change is **reverted** using a three-tier fallback: `git checkout -- <file>`, then `git rm -f`, then filesystem removal for untracked files.
- A `boundary_violation` event is logged with severity `critical` and `enforcement_action: "reverted"`.
- The violating content is captured in the violation record for forensic review.

Strict mode requires the project to be a git repository. `k6s team start` and `k6s team resume` verify this precondition and exit with an error if strict enforcement is configured outside a git repo.

#### Security hardening

- **Symlink protection.** If the violating file is a symlink, its content is not read. This prevents data exfiltration attacks where an agent creates a symlink to a sensitive file outside the project to leak its content into audit logs.
- **Path containment.** The filesystem removal fallback verifies that the resolved path is under the project root before deleting. Paths that resolve outside the project root are refused.
- **Write tool filtering.** Strict enforcement only applies to write operations (`Write`, `Edit`, `Bash`, `MultiEdit`). Read-only tool calls are not affected.

---

## How enforcement works at runtime

Boundaries are checked at two integration points:

### 1. MCP tool calls

When an agent calls `k6s_acquire_lock`, `k6s_release_lock`, or `k6s_check_path`, the Boundary Enforcer checks the requested path against the agent's rules. If the path is forbidden, the MCP tool returns an error and logs a violation.

Agents can proactively check whether a path is allowed:

```
Agent calls: k6s_check_path(path="src/backend/auth/login.ts", agent_name="frontend-dev")
Response:    { "allowed": false, "reason": "Path matches forbidden pattern: src/backend/auth/**" }
```

### 2. Claude Code hooks

The `post-tool-use` hook fires after every tool invocation. If the tool modified files, the hook handler can check those paths against the boundary rules and log violations. In advisory mode, this is a passive detection mechanism.

### Agent boundary discovery

Agents can query their own boundaries at session start:

```
Agent calls: k6s_get_boundaries(agent_name="frontend-dev")
Response: {
  "pattern": "frontend-*",
  "allowed_paths": ["src/frontend/**", "src/shared/**", "tests/frontend/**"],
  "forbidden_paths": [".env*", "src/backend/auth/**"],
  "enforcement": "advisory"
}
```

The governance instructions injected into `CLAUDE.md` tell agents to check their boundaries at the start of each session.

---

## Violation tracking

Every boundary violation is recorded in two places:

1. **Audit trail.** A `boundary_violation` event with severity `critical`, including the file path, the violation type, the enforcement action taken, and the reason.

2. **Boundary violations table.** A dedicated SQLite table that enables efficient querying of violations across sessions.

Each violation record contains:

| Field | Description |
|-------|-------------|
| `id` | Unique violation ID (ULID). |
| `session_id` | Session in which the violation occurred. |
| `agent_id` | Agent that caused the violation. |
| `timestamp` | When the violation occurred. |
| `file_path` | The path that was accessed. |
| `violation_type` | `"forbidden_path"` or `"outside_allowed"`. |
| `enforcement_action` | `"logged"` (advisory) or `"reverted"` (strict) or `"blocked"` (MCP denied). |
| `details` | Additional context (the matching rule, the operation attempted). |

---

## Resource limits

Boundaries can also enforce per-agent resource limits. The `max_tool_calls_per_session` field sets an upper bound on how many tool calls an agent matching this boundary rule may make during a single session.

```yaml
boundaries:
  - pattern: "*"
    forbidden_paths: [".env*"]
    enforcement: advisory
    max_tool_calls_per_session: 200
```

### How it works

1. Every `post-tool-use` hook invocation increments the agent's `tool_call_count` in the database (atomic SQL increment).
2. When the count first exceeds the configured limit, a `boundary_violation` event is logged with `limit_type: "tool_calls"` and severity `warning`. This event is logged only once (on the first exceedance) to avoid audit trail spam.
3. After the limit is exceeded, MCP tool responses append a `RESOURCE_LIMIT_WARNING` message advising the agent to reduce scope or end its session.
4. Enforcement is advisory: the agent can still operate. The warning gives the agent an opportunity to wrap up gracefully.

### When to use resource limits

- **Cost control.** Limit runaway agents that make hundreds of tool calls without meaningful progress.
- **Scope enforcement.** Encourage agents to stay focused on their assigned task rather than exploring the entire codebase.
- **Session hygiene.** Catch infinite loops or recursive agent behavior early.

The count resets automatically with each new session since agent records are session-scoped.

---

## Configuration examples

### Microservices project

```yaml
boundaries:
  - pattern: "auth-*"
    allowed_paths:
      - "services/auth/**"
      - "shared/types/**"
    forbidden_paths:
      - "**/*.key"
      - "**/*.pem"
    enforcement: advisory

  - pattern: "payments-*"
    allowed_paths:
      - "services/payments/**"
      - "shared/types/**"
    forbidden_paths:
      - "services/auth/**"
      - "**/*.key"
    enforcement: advisory

  - pattern: "*"
    forbidden_paths:
      - ".env*"
      - "**/*.key"
      - "**/*.pem"
      - "infrastructure/**"
    enforcement: advisory
```

### Monorepo with strict security

```yaml
boundaries:
  - pattern: "*"
    forbidden_paths:
      - ".env*"
      - "**/*.pem"
      - "**/*.key"
      - "**/secrets/**"
      - "**/credentials/**"
      - "deploy/**"
      - "terraform/**"
    enforcement: strict
```

### Single-agent project

Even with a single agent, boundaries provide value by flagging accidental modifications to sensitive files:

```yaml
boundaries:
  - pattern: "*"
    forbidden_paths:
      - ".env*"
      - "**/*.pem"
      - "**/*.key"
    enforcement: advisory
```

This is the default configuration created by `k6s init`.
