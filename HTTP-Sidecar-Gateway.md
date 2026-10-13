# HTTP Sidecar Gateway

PolicyAware is Python-first, but non-Python services can use it through a lightweight HTTP sidecar. Applications must call its governance endpoints and honor their decisions; the sidecar is not a transparent network interceptor or an OpenAI-compatible reverse proxy.

The sidecar uses Python's standard library HTTP server and keeps the base install lightweight.

The sidecar is not positioned as a high-throughput, multi-tenant, multi-region AI proxy. It does not provide transparent provider connection pooling or a fleet control plane. For those requirements, use a dedicated gateway and call PolicyAware for explicit governance checks where appropriate. Benchmark the complete path under expected concurrency before production rollout. See [Capabilities And Boundaries](Capabilities-and-Boundaries).

For services already integrated with the sidecar, a policy-only update can be picked up from a shared remote source without rebuilding the application image. A request arriving after the configured TTL expires triggers the fetch; there is no background poller or push-based update. Operators still manage service discovery, authentication, availability, traffic routing, and the policy source.

## Start

```bash
policyaware up --policy policyaware.yaml --tool-policy tool-governance.yaml --port 8080
```

## Endpoints

| Endpoint | Purpose |
| --- | --- |
| `GET /health` | Liveness check. |
| `GET /metrics` | Prometheus-compatible runtime policy and tool-governance metrics. |
| `POST /v1/check` | Run prompt/context through PolicyAware Gateway. |
| `POST /v1/tool/check` | Check MCP-style connector/action permissions. |
| `POST /v1/route` | Return policy-aware route decision. |
| `POST /v1/evaluate` | Evaluate output text for leakage and configured checks. |

## Example

```bash
curl -X POST http://127.0.0.1:8080/v1/check \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Email jane@example.com about this support case."}'
```

## Metrics

```bash
curl http://127.0.0.1:8080/metrics
```

With sidecar auth:

```bash
curl http://127.0.0.1:8080/metrics \
  -H "Authorization: Bearer replace-with-secret-token"
```

Important metrics:

```text
policyaware_requests_total
policyaware_policy_denied_total
policyaware_approval_required_total
policyaware_tool_denied_total
policyaware_tool_approval_required_total
policyaware_model_route_total
policyaware_latency_ms_sum
policyaware_latency_ms_count
```

## Blocked Action Rejection Handshake

When PolicyAware denies a prompt or gates a tool call for approval, the sidecar
adds a structured `rejection` object. Application routers should log this object
to tracing/SIEM and return it to the caller instead of flattening the result into
a vague error string.

Denied prompt shape:

```json
{
  "allowed": false,
  "decision": "deny",
  "reason_codes": ["DATA.SECRETS_DETECTED"],
  "matched_rules": ["block_secrets"],
  "trace_id": "trc_123",
  "rejection": {
    "schema_version": "0.4",
    "blocked": true,
    "status_code": 403,
    "decision": "deny",
    "reason_codes": ["DATA.SECRETS_DETECTED"],
    "matched_rules": ["block_secrets"],
    "trace_id": "trc_123"
  }
}
```

Tool approval shape:

```json
{
  "allowed": false,
  "decision": "require_approval",
  "connector_id": "github",
  "action": "create_pr",
  "rejection": {
    "blocked": true,
    "status_code": 202,
    "decision": "require_approval",
    "connector_id": "github",
    "action": "create_pr",
    "approval_required": true
  }
}
```

## Cold-Start Fallback Policy

For dynamic policy URLs, use a cache and local emergency fallback:

```bash
policyaware up \
  --policy-url s3://policy-configs/prod/policyaware.yaml \
  --policy-cache .policyaware/policy-cache.yaml \
  --fallback-policy examples/policies/emergency-fallback-deny.yaml \
  --require-auth
```

Resolution order:

```text
remote source -> last known-good cache -> local emergency fallback -> fail closed
```

Do not expose the sidecar directly to the public internet. Put normal enterprise authentication, TLS, network policy, or service mesh controls in front of it.
