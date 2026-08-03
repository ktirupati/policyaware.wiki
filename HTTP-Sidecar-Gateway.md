# HTTP Sidecar Gateway

PolicyAware is Python-first, but non-Python services can use it through a lightweight HTTP sidecar.

The sidecar uses Python's standard library HTTP server and keeps the base install lightweight.

## Start

```bash
policyaware up --policy policyaware.yaml --tool-policy tool-governance.yaml --port 8080
```

## Endpoints

| Endpoint | Purpose |
| --- | --- |
| `GET /health` | Liveness check. |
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

Do not expose the sidecar directly to the public internet. Put normal enterprise authentication, TLS, network policy, or service mesh controls in front of it.
