Khoregos integrates with industry-standard observability tools so that AI agent activity flows into the same monitoring infrastructure your organization already uses. Agents should not be a blind spot in your dashboards.

---

## Why observability matters for AI agents

Traditional application monitoring answers questions like "how many requests per second?" and "what is the p99 latency?" AI agents introduce a new class of questions:

- How many agents are active right now?
- How long are tool invocations taking?
- Are there boundary violations?
- How many audit events have been recorded this session?
- Are gate-triggering changes happening at an unusual rate?

Without observability, these questions are only answerable by manually running CLI commands. With it, they show up on dashboards, trigger alerts, and integrate into on-call workflows.

---

## OpenTelemetry

Khoregos uses the OpenTelemetry SDK for both traces and metrics. OpenTelemetry is the universal adapter: data exported via OTLP can be consumed by Grafana, Jaeger, Tempo, Datadog, and any other OTLP-compatible backend.

For LLM-native observability (prompt/completion traces, token usage, cost per generation), see the [Langfuse](#langfuse) section below.

### Configuration

```yaml
observability:
  opentelemetry:
    enabled: true
    endpoint: "http://localhost:4317"  # OTLP endpoint.
```

When `enabled` is `false` (the default), no telemetry SDK is initialized and there is zero performance overhead.

### Traces

Khoregos emits spans for:

- **Session lifecycle.** Start, stop, resume.
- **Agent lifecycle.** Spawn, complete.
- **Tool use.** Each tool invocation captured by hooks.
- **Gate resolution.** When gate events are triggered.

Spans include the session's trace ID for correlation across the entire governance timeline.

### Metrics

The following metrics are exported:

| Metric | Type | Labels | Description |
|--------|------|--------|-------------|
| `k6s_sessions_total` | Counter | — | Total number of sessions started. |
| `k6s_audit_events_total` | Counter | `event_type`, `severity` | Total audit events recorded, broken down by type and severity. |
| `k6s_active_agents` | UpDownCounter | — | Currently active agents (incremented on spawn, decremented on complete). |
| `k6s_boundary_violations_total` | Counter | `violation_type` | Total boundary violations, by type (`forbidden_path`, `outside_allowed`). |
| `k6s_tool_duration_seconds` | Histogram | — | Distribution of tool execution durations. Buckets: 0.1s, 0.5s, 1s, 5s, 10s, 30s, 60s, 300s. |
| `k6s_input_tokens_total` | Counter | `model` | Total input tokens consumed, by model. |
| `k6s_output_tokens_total` | Counter | `model` | Total output tokens consumed, by model. |
| `k6s_token_cost_usd_total` | Counter | `model` | Total estimated token cost in USD, by model. |

### Export configuration

By default, traces and metrics are exported to the configured OTLP endpoint using HTTP. The exporter uses:

- `SimpleSpanProcessor` (suited for short-lived hook processes).
- 10-second periodic metric export interval.

---

## Prometheus

Khoregos can expose a Prometheus-compatible `/metrics` endpoint for scraping.

### Configuration

```yaml
observability:
  prometheus:
    enabled: true
    port: 9090
```

When enabled, the same metrics available via OpenTelemetry are also served on a Prometheus endpoint at `http://localhost:{port}/metrics`.

### Grafana dashboard example

With Prometheus scraping Khoregos metrics, you can build Grafana dashboards showing:

- **Session activity.** `k6s_sessions_total` over time.
- **Agent count.** `k6s_active_agents` gauge.
- **Event volume.** `k6s_audit_events_total` rate, split by severity.
- **Boundary violations.** `k6s_boundary_violations_total` as an alert trigger.
- **Tool performance.** `k6s_tool_duration_seconds` histogram for latency analysis.
- **Token consumption.** `k6s_input_tokens_total` and `k6s_output_tokens_total` rates, split by model.
- **Cost tracking.** `k6s_token_cost_usd_total` cumulative cost, with per-model breakdown.

### Alert examples

```yaml
# Prometheus alert rule: boundary violation detected.
groups:
  - name: khoregos
    rules:
      - alert: BoundaryViolation
        expr: increase(k6s_boundary_violations_total[5m]) > 0
        for: 0s
        labels:
          severity: critical
        annotations:
          summary: "Agent boundary violation detected"

      - alert: HighCriticalEvents
        expr: rate(k6s_audit_events_total{severity="critical"}[5m]) > 1
        for: 1m
        labels:
          severity: warning
        annotations:
          summary: "High rate of critical audit events"

      - alert: HighTokenSpend
        expr: increase(k6s_token_cost_usd_total[1h]) > 10
        for: 0s
        labels:
          severity: warning
        annotations:
          summary: "Session token spend exceeded $10 in the last hour"
```

---

## Langfuse

[Langfuse](https://langfuse.com) is an LLM-native observability platform. While OpenTelemetry exports generic traces and metrics, Langfuse understands LLM concepts: prompts, completions, token usage, cost, and model selection. When enabled, Khoregos sends structured data that maps directly to Langfuse's data model.

### Configuration

```yaml
observability:
  langfuse:
    enabled: true
    # SECURITY: NEVER hardcode keys. Always use env var references.
    secret_key: "$LANGFUSE_SECRET_KEY"
    public_key: "$LANGFUSE_PUBLIC_KEY"
    base_url: "https://cloud.langfuse.com"  # Override for self-hosted.
    flush_at: 15          # Batch size before flush.
    flush_interval: 5000  # ms between flushes.
```

When `enabled` is `false` (the default), no Langfuse SDK is initialized and there is zero overhead.

### What gets sent

| Langfuse concept | When created | Data included |
|---|---|---|
| **Trace** | `team start` / `team resume` | Session ID, objective, operator, git branch/SHA, k6s version. |
| **Span** | `subagent-start` hook | Agent ID, agent name, role. Ended on `subagent-stop`. |
| **Generation** | `post-tool-use` hook (with token usage) | Tool name, model, input/output tokens, cache tokens, estimated cost in USD. |
| **Event** | `post-tool-use` hook (gate triggers) | Gate rule name, affected file path. |
| **Score** | `team stop` | `total_cost_usd` — session-level cumulative cost. |

Generations are nested under agent spans when agent identity is known. In single-agent sessions, they nest directly under the session trace.

### Security

- **API keys must use `$ENV_VAR` references.** Khoregos checks for hardcoded secrets on `team start`, `team stop`, and `team resume`, and prints a warning if detected.
- **Keys are redacted** in database config snapshots (stored as `[REDACTED]`).
- **Tool inputs/outputs** sent to Langfuse use the same truncation as audit events (2,000 characters).

### Self-hosted Langfuse

Override `base_url` to point at your self-hosted instance:

```yaml
observability:
  langfuse:
    enabled: true
    secret_key: "$LANGFUSE_SECRET_KEY"
    public_key: "$LANGFUSE_PUBLIC_KEY"
    base_url: "https://langfuse.internal.example.com"
```

### Short-lived process handling

Hook handlers are short-lived CLI processes. The Langfuse client flushes pending events and shuts down at the end of every hook invocation to ensure data is not lost when the process exits. The `flush_at` and `flush_interval` settings control batching behavior for longer-lived processes (like `team start --run`).

---

## Webhooks

Khoregos can dispatch HTTP POST requests to configured endpoints when specific events occur.

### Configuration

```yaml
observability:
  webhooks:
    - url: "https://hooks.slack.com/services/T00/B00/XXXX"
      events:
        - "gate_triggered"
        - "boundary_violation"
      secret: "$K6S_WEBHOOK_SECRET"
```

| Field | Description |
|-------|-------------|
| `url` | HTTP endpoint to POST to. |
| `events` | List of event types to forward. Empty means all events. |
| `secret` | HMAC secret for request signing. Supports `$ENV_VAR` syntax. |

### Webhook payload

Each webhook POST contains a JSON payload with the audit event data and session context:

```json
{
  "event": {
    "id": "01JAB...",
    "eventType": "gate_triggered",
    "sessionId": "01JAB...",
    "agentId": "01JAB...",
