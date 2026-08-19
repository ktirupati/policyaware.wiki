# Enterprise Hardening

PolicyAware includes optional production-hardening primitives.

## SQLite Session State

```bash
policyaware up \
  --policy policyaware.yaml \
  --tool-policy tool-governance.yaml \
  --session-state \
  --session-state-store sqlite \
  --session-state-db .policyaware/session-state.db \
  --require-auth
```

## Emergency Revoke List

```yaml
rules:
  - name: revoke_github_delete_branch
    reason: Emergency shutdown for GitHub branch deletion.
    when:
      tool.connector: github
      tool.action: delete_branch
```

```bash
policyaware up --policy policyaware.yaml --revoke-file emergency-revoke.yaml --require-auth
```

## Policy Checksum Pinning

```bash
policyaware up \
  --policy-url s3://policy-configs/prod/policyaware.yaml \
  --policy-sha256 expected-policy-sha256 \
  --require-auth
```

If checksum validation fails during remote refresh, PolicyAware logs a
`CRITICAL` event through `policyaware.policy_source`, rejects the downloaded
policy, and attempts the last known-good cache. Failed checksum downloads do not
overwrite the cache. If no valid cached or fallback policy exists, enforcement
fails closed.

## Cold-Start Fallback Policy

```bash
policyaware up \
  --policy-url s3://policy-configs/prod/policyaware.yaml \
  --policy-sha256 expected-policy-sha256 \
  --policy-cache .policyaware/policy-cache.yaml \
  --policy-timeout-seconds 5 \
  --policy-retry-base-seconds 1 \
  --policy-retry-max-seconds 60 \
  --policy-retry-jitter-seconds 0.25 \
  --fallback-policy examples/policies/emergency-fallback-deny.yaml \
  --require-auth
```

Startup order:

```text
remote source -> last known-good cache -> local emergency fallback -> fail closed
```

Use this when containers may start during a cloud storage, DNS, or network
outage. The fallback should be highly restrictive; the bundled example denies
all requests.

Remote refreshes use strict timeouts plus exponential backoff with jitter so
many service replicas do not retry a slow central policy source in lockstep.

Dynamic refreshes atomically replace the active policy engine instead of
mutating it in place. Audit and telemetry paths store serialized decisions and
trace fields, not references to old `PolicyEngine` objects. Once in-flight
requests finish, old parsed policies are eligible for normal Python garbage
collection.

## Blocked Action Handshake

Preserve PolicyAware rejection objects across API boundaries so upstream
services and distributed tracing receive the same denial facts.

```python
from policyaware import Gateway, GatewayRequest, policy_rejection

gateway = Gateway.from_policy_file("policyaware.yaml")
response = gateway.chat(
    GatewayRequest(
        tenant="acme",
        app="support-api",
        user={"role": "support_agent"},
        context={"region": "us", "risk": "low"},
        messages=[{"role": "user", "content": "Use secret_api_key_abcdefghijklmnop"}],
    )
)

rejection = policy_rejection(response)
if rejection:
    print(rejection.model_dump(mode="json"))
```

The payload includes `decision`, `reason_codes`, `matched_rules`, `trace_id`,
approval status, and remediation. Runtime telemetry also emits
`policyaware.blocked`, `policyaware.reason_codes`, and
`policyaware.matched_rules`.

## Signed Audit Traces

```bash
set POLICYAWARE_AUDIT_SIGNING_SECRET=replace-with-secret
policyaware up --policy policyaware.yaml --audit-signing-env POLICYAWARE_AUDIT_SIGNING_SECRET
```

These features help teams harden open-source deployments without requiring a managed SaaS control plane.
