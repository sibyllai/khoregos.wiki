Khoregos includes a built-in real-time audit dashboard. It serves a self-contained HTML page over HTTP with SSE-powered live updates, giving operators a visual view of governance events during active sessions and for post-session review.

---

## Quick start

```bash
# Launch the dashboard for the active session.
k6s dashboard

# Launch with team start.
k6s team start "implement auth" --dashboard
```

The dashboard opens in your default browser at `http://localhost:6100`.


![k6s-dashboard](https://github.com/user-attachments/assets/2cc3ac33-7f39-4efd-a9b5-71874be62e42)

---

## How it works

The dashboard is a single `node:http` server with no framework dependencies. It serves:

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | Self-contained HTML page (all CSS and JS inline). |
| `/events` | GET | SSE event stream with 15-second heartbeat. |
| `/api/events` | GET | Paginated audit events (JSON). |
| `/api/sessions` | GET | Session list for the session selector. |
| `/api/cost` | GET | Cost summary, breakdown by model and agent. |
| `/api/agents` | GET | Agent list with state and tool call counts. |
| `/api/review` | GET | Sensitive review items (gate triggers + boundary violations). |
| `/api/transcript` | GET | Transcript entries with optional `role` filter and `limit`. |
| `/api/push` | POST | Receive events from hooks for immediate SSE broadcast. |

### Two delivery paths

Events reach the dashboard through two complementary paths:

1. **Push (immediate).** Hook handlers (`post-tool-use`, `subagent-start`, `subagent-stop`, `session-stop`) fire-and-forget HTTP POST to `/api/push` with a 50ms timeout. This delivers events to the browser within milliseconds of occurrence.

2. **Poll (fallback).** The server polls SQLite every 2 seconds for new rows (`WHERE session_id = ? AND rowid > ?`). This catches any events the push path missed (e.g., if the dashboard started after some events were recorded, or if the push request timed out).

Events are deduplicated by ID using a bounded Set (pruned at 10,000 entries).

---

## CLI usage

### Standalone

```bash
k6s dashboard [--port <N>] [--host <H>] [--no-open] [--session <id|latest>]
```

| Flag | Default | Description |
|------|---------|-------------|
| `--port <N>` | `6100` | HTTP port. |
| `--host <H>` | `localhost` | Host to bind to. |
| `--no-open` | — | Do not open browser automatically. |
| `--session <id>` | `latest` | Session ID to display. Uses active daemon session if available, otherwise the most recent session. |

The command blocks until interrupted with Ctrl+C, then shuts down gracefully.

### With `team start`

```bash
k6s team start "objective" --dashboard
```

The `--dashboard` flag:

1. Spawns `k6s dashboard --no-open --session <id> --port <N>` as a detached background process.
2. Writes the PID to `.khoregos/dashboard.pid`.
3. Stores `dashboard_port` in the daemon state file.
4. Opens the dashboard in the browser.

When `k6s team stop` runs, it kills the dashboard process and cleans up the PID file.

---

## Configuration

Add a `dashboard` section to `k6s.yaml`:

```yaml
dashboard:
  port: 6100          # HTTP port.
  host: localhost      # Host to bind to.
  open_browser: true   # Auto-open browser on launch.
```

All fields are optional and have sensible defaults. CLI flags override config values.

---

## Dashboard features

### Design

The dashboard matches the Khoregos website's dark-first design language:

- **Dark theme** (`#0B0B09` background, `#F0900A` amber accent, `#F0EDE7` text) with a light theme toggle.
- **Fonts:** Plus Jakarta Sans (body), IBM Plex Mono (data/code).
- **Grain overlay:** SVG fractal noise, fixed position.
- **Animations:** `fadeUp` on new table rows.

### Layout

- **Header:** Session ID, status badge (live/reconnecting), duration timer, session selector, theme toggle, JSON/CSV export buttons.
- **Filter bar:** Event type, severity, agent dropdown, text search, column visibility toggles (Time, Agent, Files), transcript toggle, auto-scroll toggle.
- **Timeline sparkline:** SVG chart showing events per minute over the last 30 minutes.
- **Main grid:** Audit trail table (primary) + sidebar (cost summary, agent cards, sensitive review panel).

### Audit trail table

Columns: sequence number, timestamp, event type (color-coded badge), severity, agent ID, action, files affected (hidden by default). Column visibility is persisted in `localStorage`.

### Cost summary

Shows total session cost in USD, input/output token counts. Updated in real time via SSE cost events.

### Agent cards

Shows each agent with a status dot (green = active, gray = completed), name, and tool call count. The agent dropdown filter updates dynamically as agents spawn.

### Sensitive review panel

Filters `gate_triggered` and `boundary_violation` events. Groups by file path with amber left-border highlight. Each item shows the rule name and triggering file.

### Transcript panel

A **Transcript** checkbox on the filter bar toggles a panel showing the conversation transcript for the current session. Entries display:

- **Role badge** (user = blue, assistant = green) with model name.
- **Timestamp** and **token counts** (input/output).
- **Redacted badge** for entries where content was redacted.
- **Content** (collapsed by default for long entries).

The transcript is fetched lazily on first toggle and the visibility preference is persisted in `localStorage`. If transcript storage is disabled in the project config, the panel shows an empty state.

### Auto-scroll

Enabled by default. Pauses when the user scrolls up from the bottom. A "Resume auto-scroll" button appears at the bottom of the viewport.

### Desktop notifications

Requests `Notification` permission on first load. Critical-severity events trigger a desktop notification with the event action text.

### Export

- **JSON:** Exports filtered events as a formatted JSON file.
- **CSV:** Exports filtered events as a CSV file with columns: sequence, timestamp, event_type, severity, agent_id, action.

### Session switching

The session selector dropdown lists the 20 most recent sessions. Selecting a different session reloads all data (events, cost, agents, review items) for that session.

### Responsive layout

- `> 1200px`: Two-column grid (audit table + sidebar).
- `768px – 1200px`: Narrower sidebar.
- `< 768px`: Single column, sidebar below table.

---

## Architecture

```
Hook handlers ──POST /api/push──► DashboardServer ──SSE──► Browser
                                       │
                                  poll every 2s
                                       │
                                    SQLite DB
```

The dashboard process is stateless beyond its SSE client map and dedup set. All data comes from SQLite. Multiple dashboards can run simultaneously against the same database (each polls independently).

---

## Security considerations

- The dashboard binds to `localhost` by default. It is not designed for public-facing deployment.
- All data rendered in the browser is escaped via DOM `textContent` methods (no raw HTML injection).
- No CORS headers are set — the dashboard is same-origin only, preventing cross-origin exfiltration of audit data.
- The `/api/push` endpoint accepts JSON up to 64 KB. Larger payloads are rejected with HTTP 413.
