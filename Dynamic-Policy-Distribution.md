# Dynamic Policy Distribution

PolicyAware can load policies from a central file, HTTP(S) source, AWS S3, Google Cloud Storage, or ADLS Gen2 path, refresh on a TTL, cache the last known-good policy, and fail closed by default. On a request, configured SDK instances and sidecars check whether the TTL has elapsed and fetch the source when needed. This is not background polling or a push-based central control server.

For services already integrated with PolicyAware, a policy-only change can reach the running SDK or sidecar without rebuilding the application image. Initial integration, changed application logic, or changed routing still requires an application or deployment update.

The sidecar exposes governance check endpoints. Applications must send requests to those endpoints and honor the decision; it does not transparently intercept model traffic or act as an OpenAI-compatible reverse proxy. The refresh TTL determines when a subsequent request triggers a fetch; this should not be described as an instantaneous fleet-wide revoke.

For multi-layer enterprise stacks, combine dynamic policy distribution with
[Policy Composition](Policy-Composition). Composition defines predictable
hierarchy and override behavior across global, compliance, region, tenant, app,
and local policy layers. A common pattern is to run `policyaware policy compose`
in CI, validate the composed policy, then publish the composed artifact to S3,
GCS, ADLS Gen2, HTTP storage, or another central configuration source.

## Sidecar With Central Policy URL

```bash
set POLICYAWARE_SIDECAR_TOKEN=replace-with-sidecar-token
set POLICYAWARE_POLICY_TOKEN=replace-with-policy-source-token

policyaware up \
  --policy-url https://policy.internal.example.com/policyaware.yaml \
  --tool-policy tool-governance.yaml \
  --policy-refresh-seconds 30 \
  --policy-timeout-seconds 5 \
  --policy-retry-base-seconds 1 \
  --policy-retry-max-seconds 60 \
  --policy-retry-jitter-seconds 0.25 \
  --policy-cache .policyaware/policy-cache.yaml \
  --fallback-policy examples/policies/emergency-fallback-deny.yaml \
  --require-auth
```

## Python SDK

```python
from policyaware import Gateway

gateway = Gateway.from_policy_source(
    "https://policy.internal.example.com/policyaware.yaml",
    refresh_seconds=30,
    timeout_seconds=5,
    cache_file=".policyaware/policy-cache.yaml",
    fallback_policy_file="examples/policies/emergency-fallback-deny.yaml",
    auth_token="replace-with-policy-source-token",
    fail_closed=True,
    retry_base_seconds=1,
    retry_max_seconds=60,
    retry_jitter_seconds=0.25,
)
```

## Cold-Start Fallback Policy

Use a cache and a restrictive local fallback policy for container cold starts:

```bash
policyaware up \
  --policy-url s3://policy-configs/prod/policyaware.yaml \
  --policy-cache .policyaware/policy-cache.yaml \
  --fallback-policy examples/policies/emergency-fallback-deny.yaml \
  --require-auth
```

Startup order:

```text
remote source -> last known-good cache -> local emergency fallback -> fail closed
```

This prevents a microservice from running without policy if cloud storage, DNS,
or the network is unavailable during startup. The bundled fallback policy denies
all requests by default.

## AWS S3 Policy Source

```bash
pip install "policyaware[providers]"

policyaware up \
  --policy-url s3://policy-configs/prod/policyaware.yaml \
  --policy-refresh-seconds 30 \
  --policy-cache .policyaware/policy-cache.yaml \
  --fallback-policy examples/policies/emergency-fallback-deny.yaml \
  --require-auth
```

PolicyAware uses the normal AWS credential chain used by `boto3`.

## Google Cloud Storage Policy Source

```bash
pip install "policyaware[gcp]"

policyaware up \
  --policy-url gs://policy-configs/prod/policyaware.yaml \
  --policy-refresh-seconds 30 \
  --policy-cache .policyaware/policy-cache.yaml \
  --require-auth
```

PolicyAware uses Google Application Default Credentials through `google-cloud-storage`.

## ADLS Gen2 Policy Source

Install the optional Azure extra:

```bash
pip install "policyaware[azure]"
```

Use an ADLS Gen2 URI:

```bash
policyaware up \
  --policy-url abfss://policy-configs@acmeai.dfs.core.windows.net/prod/policyaware.yaml \
  --policy-refresh-seconds 30 \
  --policy-cache .policyaware/policy-cache.yaml \
  --require-auth
```

If no token is supplied, PolicyAware uses Azure `DefaultAzureCredential`. You can also pass a SAS token through `POLICYAWARE_POLICY_TOKEN`.

## Pull A Policy

```bash
policyaware policy pull \
  https://policy.internal.example.com/policyaware.yaml \
  --out policyaware.yaml \
  --cache .policyaware/policy-cache.yaml \
  --force
```

## Thread-Safe Refresh Behavior

Dynamic policy refreshes do not mutate the active policy engine in place.
PolicyAware loads the source, validates the YAML, constructs a new policy engine,
and then atomically swaps the active snapshot and engine under a lock.

An in-flight request uses one complete policy object. It does not mix rules from
the old policy and the new policy during refresh.

Audit and telemetry paths store serialized request, response, decision,
reason-code, and matched-rule fields. They do not retain references to old
`PolicyEngine` objects, so after in-flight requests finish, old parsed policies
are eligible for normal Python garbage collection.

## Timeout And Retry-Storm Protection

PolicyAware protects remote refreshes with:

- strict fetch timeout, default `5` seconds
- refresh TTL, default `60` seconds
- exponential backoff after failed refreshes
- jitter to avoid synchronized retries across many replicas
- last known-good cache
- restrictive emergency fallback policy
- fail-closed behavior when no valid policy can be loaded

If a central HTTP/S3/GCS/ADLS source slows down, PolicyAware does not retry on
every request. It schedules the next attempt using backoff and jitter while
continuing to use the active policy when one is already loaded.

## Checksum Failure Behavior

When `--policy-sha256` is configured and a downloaded policy does not match the
expected checksum, PolicyAware logs a `CRITICAL` event through
`policyaware.policy_source`, rejects the downloaded policy, and attempts the
last known-good cache. The invalid download is not written to cache. If no valid
cache or fallback exists, enforcement fails closed.

## Emergency Revoke Pattern

1. Compliance updates the central policy YAML.
2. Running sidecars refresh after `--policy-refresh-seconds`.
3. New requests follow the updated allow, deny, redact, route, or approval rules.
4. Audit traces record the resulting policy decisions.

PolicyAware does not provide a fully managed admin dashboard in this lightweight open-source mode, but it provides the primitives needed for central distribution without redeploying every agent.
