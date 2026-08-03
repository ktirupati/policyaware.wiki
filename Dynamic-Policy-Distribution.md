# Dynamic Policy Distribution

PolicyAware can load policies from a central file, HTTP(S) source, AWS S3, Google Cloud Storage, or ADLS Gen2 path, refresh on a TTL, cache the last known-good policy, and fail closed by default.

This helps teams running many agents avoid waiting for every application deployment when compliance teams need to revoke or tighten permissions.

## Sidecar With Central Policy URL

```bash
set POLICYAWARE_SIDECAR_TOKEN=replace-with-sidecar-token
set POLICYAWARE_POLICY_TOKEN=replace-with-policy-source-token

policyaware up \
  --policy-url https://policy.internal.example.com/policyaware.yaml \
  --tool-policy tool-governance.yaml \
  --policy-refresh-seconds 30 \
  --policy-cache .policyaware/policy-cache.yaml \
  --require-auth
```

## Python SDK

```python
from policyaware import Gateway

gateway = Gateway.from_policy_source(
    "https://policy.internal.example.com/policyaware.yaml",
    refresh_seconds=30,
    cache_file=".policyaware/policy-cache.yaml",
    auth_token="replace-with-policy-source-token",
    fail_closed=True,
)
```

## AWS S3 Policy Source

```bash
pip install "policyaware[providers]"

policyaware up \
  --policy-url s3://policy-configs/prod/policyaware.yaml \
  --policy-refresh-seconds 30 \
  --policy-cache .policyaware/policy-cache.yaml \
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

## Emergency Revoke Pattern

1. Compliance updates the central policy YAML.
2. Running sidecars refresh after `--policy-refresh-seconds`.
3. New requests follow the updated allow, deny, redact, route, or approval rules.
4. Audit traces record the resulting policy decisions.

PolicyAware does not provide a fully managed admin dashboard in this lightweight open-source mode, but it provides the primitives needed for central distribution without redeploying every agent.
