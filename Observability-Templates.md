# Observability Templates

PolicyAware includes templates for connecting traces and metrics to existing monitoring and compliance systems.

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

Use these outputs with Grafana, Prometheus, OpenTelemetry Collector, SIEM, or GRC tools.
