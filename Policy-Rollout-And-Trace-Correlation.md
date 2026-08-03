# Policy Rollout And Trace Correlation

PolicyAware supports safer policy changes with shadow evaluation, canary enforcement, and trace correlation.

## Shadow Evaluation

```bash
policyaware up \
  --policy policyaware.yaml \
  --rollout-policy candidate-policy.yaml \
  --rollout-mode shadow \
  --rollout-percentage 100 \
  --require-auth
```

Shadow mode records what the candidate policy would decide, but still enforces the current policy.

## Canary Enforcement

```bash
policyaware up \
  --policy policyaware.yaml \
  --rollout-policy candidate-policy.yaml \
  --rollout-mode enforce \
  --rollout-percentage 10 \
  --require-auth
```

Canary mode enforces the candidate policy for the selected traffic percentage.

## Trace Correlation

Audit traces include:

- `parent_trace_id`
- `session_id`

Pass them in request context or metadata to connect multi-agent and downstream tool workflows.

## Governance Dashboard

```bash
policyaware audit dashboard .policyaware/traces.jsonl --out .policyaware/governance-dashboard.html
policyaware audit dashboard-sqlite --db .policyaware/audit.db --out .policyaware/governance-dashboard.html
```

The dashboard summarizes decisions, risk tiers, top apps, estimated cost, latency, signed traces, sessions, and parent trace relationships.

