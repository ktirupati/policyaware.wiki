# Observability Templates

PolicyAware includes templates for connecting traces and metrics to existing monitoring and compliance systems. It supports both batch export from audit traces and live runtime metrics from the HTTP sidecar.

## Files

```text
examples/observability/grafana-dashboard.json
examples/observability/otel-collector-config.yaml
examples/observability/prometheus-policyaware.yml
```

## Generate Local Metrics

```bash
policyaware observability prometheus .policyaware/traces.jsonl --out .policyaware/metrics.prom
policyaware observability otel-json .policyaware/traces.jsonl --out .policyaware/otel-spans.json
```

## Live Runtime Metrics

```bash
policyaware up --policy policyaware.yaml --tool-policy tool-governance.yaml --port 8080
curl http://127.0.0.1:8080/metrics
```

Important metric names:

```text
policyaware_requests_total
policyaware_policy_decisions_total{decision="deny"}
policyaware_policy_denied_total
policyaware_approval_required_total
policyaware_redactions_total
policyaware_reason_codes_total
policyaware_model_route_total
policyaware_latency_ms_sum
policyaware_latency_ms_count
policyaware_tool_decisions_total
policyaware_tool_denied_total
policyaware_tool_approval_required_total
policyaware_eval_failures_total
```

OpenTelemetry-shaped runtime events include blocked-action attributes:

```json
{
  "name": "policyaware.gateway.request",
  "attributes": {
    "policyaware.decision": "deny",
    "policyaware.blocked": true,
    "policyaware.reason_codes": ["DATA.SECRETS_DETECTED"],
    "policyaware.matched_rules": ["block_secrets"],
    "policyaware.trace_id": "trc_123"
  }
}
```

Tool events include `policyaware.connector_id`, `policyaware.action`,
`policyaware.approval_required`, and `policyaware.blocked`.

Use these outputs with Grafana, Prometheus, OpenTelemetry Collector, Datadog Agent OpenMetrics checks, SIEM, or GRC tools.
