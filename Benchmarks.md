# Lightweight Benchmarks

PolicyAware benchmark guidance helps teams estimate governance overhead before production rollout.

## What To Measure

| Area | Why |
| --- | --- |
| `DataProtectionEngine.inspect(...)` | Sensitive-data checks must be fast enough for request-time use. |
| `PolicyEngine.decide(...)` | Deny-by-default policy should add low overhead. |
| `ToolPolicyEngine.decide(...)` | Agent tool checks should run before every tool call. |
| `policyaware scan ./repo` | Local and CI scanning should remain practical. |
| `to_agt_*` evidence helpers | Evidence export should be near-zero overhead. |

## CLI

```bash
policyaware scan ./my-ai-app --format html,json
```

The terminal dashboard reports scan time, files scanned, and findings.
