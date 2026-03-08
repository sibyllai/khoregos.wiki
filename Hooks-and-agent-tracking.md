Claude Code lifecycle hooks are the non-cooperative integration channel. They fire after agent actions regardless of whether the agent uses MCP tools. This is the safety net that ensures the audit trail is comprehensive even when agents ignore governance instructions.

---

## Why hooks are essential

The MCP server is a cooperative channel: agents must choose to call `k6s_log`, `k6s_acquire_lock`, and other tools. The governance instructions in `CLAUDE.md` tell agents to do this, and well-behaved agents comply.

But compliance is not guaranteed. An agent might:

- Skip MCP calls to save tokens.
- Drift from its instructions during a long, complex task.
- Be influenced by prompt injection in a file it reads.
- Simply not understand the governance instructions.

Hooks solve this. Claude Code fires hook events after every tool invocation and at agent lifecycle boundaries. Khoregos captures these events automatically. Even if an agent never calls a single MCP tool, its file modifications, Bash commands, and lifecycle events are all recorded.

---

## Hook types

Khoregos registers four hooks in `.claude/settings.json`:

### `PostToolUse`

Fires after every tool invocation by any agent.

**What Khoregos captures:**

| Data | Source | Description |
|------|--------|-------------|
| Tool name | Hook payload | Which tool was used (e.g., `Write`, `Bash`, `Read`). |
| Tool input | Hook payload | What arguments were passed (file path, command, etc.). |
| Tool output | Hook payload | First 2,000 characters of the result. |
| Duration | Hook payload | How long the tool execution took (milliseconds). |
| Files affected | Parsed from input | File paths extracted from tool arguments and Bash commands. |
| Agent identity | Correlated from `session_id` | Which agent made the call. |
| Severity | Classified from content | `info`, `warning`, or `critical` based on files and commands. |
| Gate matches | Pattern matching | Whether any affected files match gate rules. |
| Token usage | Transcript JSONL | Input, output, and cache tokens consumed by this API call. |
| Cost estimate | Calculated | Estimated USD cost based on model pricing. |

**Processing flow:**

1. Read hook payload from stdin (bounded to 1 MB to prevent memory exhaustion).
2. Parse JSON. Skip internal tools (`TaskCreate`, `TaskUpdate`, `TaskComplete`, `TodoRead`, `TodoWrite`).
3. Resolve the project root and load the daemon state to find the active session.
4. Load the signing key and session trace ID.
5. Correlate the Claude Code `session_id` field to a registered agent record.
6. Extract file paths from tool input (for file operations) or parse them from Bash commands (heuristic).
7. Classify severity based on affected files and command content.
8. Check gate patterns. If a modified file matches a gate's `file_patterns`, log a `gate_triggered` event with `sensitive_needs_review`.
9. Log a `tool_use` audit event, HMAC-signed and chained.
10. Record tool duration as a telemetry metric.
11. **Token usage capture.** Read the Claude Code transcript JSONL (path provided in the hook payload as `transcript_path`) incrementally from a byte offset. Find the assistant message containing the `tool_use_id` for this call. Extract `input_tokens`, `output_tokens`, `cache_creation_input_tokens`, `cache_read_input_tokens`, and `model`. Insert a `cost_records` row and update session-level token aggregates. Emit `k6s_input_tokens_total`, `k6s_output_tokens_total`, and `k6s_token_cost_usd_total` OTel metrics.
12. **Transcript ingestion.** If `transcript.store` is `full` or `usage-only`, store new conversation entries in the `transcript_entries` table. Content is processed through PII redaction patterns and thinking-block stripping before storage. In `usage-only` mode, only token metadata is stored (no message content).
13. **Langfuse generation.** If Langfuse is enabled, record a generation event with the tool name, model, token usage, and cost. Generations are nested under agent spans when agent identity is known. Gate-triggered events are also sent as Langfuse events.

### `SubagentStart`

Fires when a new teammate agent is spawned by the lead agent.

**What Khoregos does:**

1. Parse the hook payload for the agent name and Claude session ID.
2. Register the agent in the database (`agents` table) with `state: "active"`.
3. Log an `agent_spawn` audit event.
4. Increment the `k6s_active_agents` metric.
5. If Langfuse is enabled, create an agent span nested under the session trace.

### `SubagentStop`

Fires when a teammate agent completes or is terminated.

**What Khoregos does:**

1. Parse the hook payload for the agent identifier.
2. Mark the agent as `completed` in the database.
3. Log an `agent_complete` audit event.
4. Decrement the `k6s_active_agents` metric.
5. If Langfuse is enabled, end the agent span.

### `Stop`

Fires when the Claude Code session ends (normal exit or killed process).

**What Khoregos does:**

When `session.end_on_claude_exit` is `true` (the default):

1. Log a `session_complete` audit event.
2. Mark the session as `completed` in the database.
3. Remove the daemon state file.

When `session.end_on_claude_exit` is `false`:

1. Log a `session_complete` audit event noting the k6s session was kept alive.
2. The session remains `active` and the daemon state file is preserved.
3. The user must run `k6s team stop` explicitly to end the session.

This option is useful when multiple Claude Code invocations should share a single governed session without requiring a resume between each one.

---

## Agent identity correlation

One of the most important functions of the hook system is attributing actions to specific agents.

### The problem

When multiple agents are running in parallel, each fires `PostToolUse` events. The hook payload includes a `session_id` field from Claude Code that identifies which agent instance made the call. But this is Claude Code's internal session ID, not a Khoregos agent ID.

### The solution

1. When `SubagentStart` fires, Khoregos registers the agent and stores the Claude `session_id` in the `claude_session_id` column of the `agents` table.
2. When `PostToolUse` fires, Khoregos looks up the `session_id` from the payload in the `agents` table to find the matching agent.
3. The audit event is then attributed to that agent by name.

### Fallback

If correlation fails (e.g., the agent was not registered because the `SubagentStart` hook did not fire), the event is attributed to `"primary"` for single-agent sessions or `"unknown_agent"` for multi-agent sessions. The event is still logged -- attribution failure never prevents audit capture.

---

## Sensitive file detection

The `PostToolUse` hook integrates with the gate system to flag sensitive file modifications. When a tool modifies a file that matches a gate rule's `file_patterns`, the hook handler:

1. Logs the normal `tool_use` event.
2. Also logs a `gate_triggered` event with `sensitive_needs_review: true` in the details.
3. The gate event includes the matching rule name, the file path, and the trigger pattern.

This creates a natural review queue: after a session, running `k6s audit show --type gate_triggered` shows every sensitive file change that needs human review.

---

## Dependency change detection

After logging the `tool_use` event, the `PostToolUse` handler checks whether any affected files are named `package.json`. When one is found, it diffs the current file against the last committed version using `git show HEAD:<path>`.

For each dependency that was added, removed, or had its version changed (in both `dependencies` and `devDependencies`), a separate audit event is logged:

| Event type | Logged when |
|------------|-------------|
| `dependency_added` | A new package appears. |
| `dependency_removed` | A package is no longer present. |
| `dependency_updated` | A package's version string changed. |

Each event includes the package name, old and new versions, and the file path. All dependency events are classified as `warning` severity.

**Edge cases:**

- If the file is new (not yet committed), all current dependencies are treated as `dependency_added`.
- If the project is not a git repository, no dependency events are logged.
- If `package.json` is malformed, the handler writes a warning to stderr and continues without logging dependency events.
- `package-lock.json` is intentionally excluded — transitive dependency changes are too noisy for event-level tracking.

---

## Bash command analysis

When the tool is `Bash`, the hook handler uses heuristics to extract file paths from the command string. This populates the `files_affected` field for commands like:

```bash
cp src/old.ts src/new.ts
rm -rf dist/
cat src/config.ts
```

The path extractor (`extractPathsFromBashCommand` in `src/engine/severity.ts`) is deliberately conservative. It filters out:

- URLs (`https://...`).
- JSON fragments.
- MIME types.
- Shell flags (`-rf`, `--verbose`).
- Virtual paths (`/dev/null`).
- JavaScript expressions (`require()`, `console.log`).

The severity classifier also inspects Bash commands for dangerous operations: `rm`, `kill`, `chmod`, `chown`, `curl`, and `wget` all result in a `warning` severity classification.

---

## Hook registration

Hooks are registered in `.claude/settings.json` during `k6s team start`:

```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "",
      "hooks": [{ "type": "command", "command": "\"/path/to/k6s\" hook post-tool-use", "timeout": 10 }]
    }],
    "SubagentStart": [{
      "matcher": "",
      "hooks": [{ "type": "command", "command": "\"/path/to/k6s\" hook subagent-start", "timeout": 10 }]
    }],
    "SubagentStop": [{
      "matcher": "",
      "hooks": [{ "type": "command", "command": "\"/path/to/k6s\" hook subagent-stop", "timeout": 10 }]
    }],
    "Stop": [{
      "matcher": "",
      "hooks": [{ "type": "command", "command": "\"/path/to/k6s\" hook session-stop", "timeout": 10 }]
    }]
  }
}
```

The `matcher` field is empty (`""`), meaning hooks fire for all tool invocations. The `timeout` is 10 seconds -- hook handlers must complete within this window or Claude Code proceeds without waiting.

The `k6s` executable path is resolved to an absolute path and shell-quoted to handle paths with spaces.

---

## Critical constraint

Claude Code hooks fire **after** tool execution, not before. There is no mechanism to block an agent mid-action.

This means:

- **Advisory governance is real-time.** Violations are logged as they happen.
- **Strict governance is post-hoc.** The change happens first, then Khoregos detects and reverts it.
- **Interactive blocking (approve/deny before the action) is not possible** with the current Claude Code hook architecture.

All feature design must account for this constraint. Khoregos cannot prevent an agent from writing to a forbidden file. It can only detect the write after it happens and revert it.
