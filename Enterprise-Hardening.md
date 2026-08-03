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

## Signed Audit Traces

```bash
set POLICYAWARE_AUDIT_SIGNING_SECRET=replace-with-secret
policyaware up --policy policyaware.yaml --audit-signing-env POLICYAWARE_AUDIT_SIGNING_SECRET
```

These features help teams harden open-source deployments without requiring a managed SaaS control plane.

