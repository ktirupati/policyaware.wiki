# Security Boundaries

PolicyAware supports two practical deployment modes.

## Embedded SDK Mode

Embedded SDK mode runs inside your Python application:

```python
from policyaware import Gateway

gateway = Gateway.from_policy_file("policyaware.yaml")
```

This is best for fast adoption, local development, CI tests, Python RAG pipelines, and application-owned governance checks.

Important boundary: embedded SDK mode is not a hard isolation boundary. If an attacker achieves Remote Code Execution inside the same Python process, they may be able to bypass local checks or alter application control flow.

## Authenticated Sidecar / Gateway Mode

For stronger enterprise separation, run PolicyAware out of process:

```bash
set POLICYAWARE_SIDECAR_TOKEN=replace-with-secret-token
policyaware up --policy policyaware.yaml --tool-policy tool-governance.yaml --require-auth
```

Then call it before model or tool execution:

```bash
curl -X POST http://127.0.0.1:8080/v1/check \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer replace-with-secret-token" \
  -d '{"prompt": "Email jane@example.com"}'
```

Sidecar mode helps teams separate the AI governance layer from the application runtime with separate process memory, service identity, deployment lifecycle, audit stream, private networking, and service mesh or API gateway controls.

## Recommended Controls

- Keep the sidecar private.
- Require bearer auth with `POLICYAWARE_SIDECAR_TOKEN` and `--require-auth`.
- Use TLS or mTLS at the platform layer.
- Run with least-privilege service identity.
- Export audit traces and metrics to central observability, SIEM, or GRC systems.
- Keep CI gates for policy validation, policy/tool contract drift, and local code scanning.

PolicyAware is the AI governance layer. It is not a replacement for application security testing, sandboxing, IAM, secrets management, WAF/API gateway controls, container isolation, or secure SDLC.

