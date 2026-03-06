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

Khoregos uses the OpenTelemetry SDK for both traces and metrics. OpenTelemetry is the universal adapter: data exported via OTLP can be consumed by Grafana, Jaeger, Tempo, LangFuse, Datadog, and any other OTLP-compatible backend.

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
    "action": "Sensitive file modified: Security File Changes — src/auth/config.ts",
    "severity": "warning"
  },
  "session": {
    "sessionId": "01JAB...",
    "traceId": "9f07b3e0-56fe-4dc1-997a-a0d4ec880fe5"
  },
  "timestamp": "2026-02-20T14:30:00Z"
}
```

### Request signing

If a `secret` is configured, the webhook request includes an `X-K6s-Signature` header containing an HMAC-SHA256 signature of the request body. The receiving endpoint can verify this signature to confirm the request came from Khoregos.

### Retry policy

Webhook delivery uses 3 total attempts with exponential backoff delays of 1 second and 4 seconds between attempts.

### Delivery semantics

- Dispatch is fire-and-forget from the audit logger and never blocks event persistence.
- Delivery errors are caught and logged to stderr so webhook failures do not crash the process.
- In short-lived hook subprocesses, retries still run in-process and can add latency before the hook exits.

### Use cases

| Integration | Events to subscribe | Purpose |
|-------------|-------------------|---------|
| Slack. | `gate_triggered`, `boundary_violation`. | Notify team when sensitive changes occur. |
| PagerDuty. | `boundary_violation` (critical). | Alert on-call when boundaries are breached. |
| CI/CD pipeline. | `session_complete`. | Trigger a build/test after an agent session completes. |
| SIEM. | All events. | Feed the full audit stream into security information management. |

---

## Telemetry diagnostics

Khoregos includes diagnostic commands for verifying observability configuration:

### Smoke test

```bash
k6s telemetry smoke
```

Verifies that OpenTelemetry and Prometheus are configured correctly by emitting test spans and metrics.

### Standalone serve

```bash
k6s telemetry serve
```

Starts the telemetry daemon standalone, useful for debugging metric export without running a full session.

---

## Performance considerations
