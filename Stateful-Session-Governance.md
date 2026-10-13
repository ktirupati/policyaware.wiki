# Stateful Session Governance

PolicyAware can track cumulative behavior across a conversation, user session, or agent run.

This helps detect slow exfiltration patterns where each individual request looks harmless, but the session gradually accumulates sensitive data or repeated tool activity.

This is threshold-based session governance, not semantic conversation understanding. The application must pass a stable session identifier and invoke PolicyAware on the requests and tool actions to be governed. PolicyAware does not automatically infer gradual topic drift, model arbitrary dialogue branches, or replace a conversation orchestration framework. See [Capabilities And Boundaries](Capabilities-and-Boundaries).

## Enable In The Sidecar

```bash
policyaware up \
  --policy policyaware.yaml \
  --tool-policy tool-governance.yaml \
  --session-state \
  --max-session-sensitive-findings 10 \
  --max-session-tool-calls 25 \
  --max-same-tool-action 10 \
  --require-auth
```

## Python SDK

```python
from policyaware import Gateway, SessionStateMonitor

gateway = Gateway.from_policy_file("policyaware.yaml")
gateway.session_monitor = SessionStateMonitor(
    max_sensitive_findings_per_session=10,
    max_tool_calls_per_session=25,
    max_same_tool_action_per_session=10,
)
```

## What It Tracks

- cumulative sensitive findings across prompts
- cumulative sensitive findings across outputs
- total tool calls in a session
- repeated calls to the same connector/action

## Session Identity

PolicyAware resolves session identity from `metadata.session_id`, `context.session_id`, `context.conversation_id`, `user.id`, or tenant/application fallback identity.

The default monitor is in-memory and process-local. For multi-replica production deployments, use sticky sessions or extend the monitor with shared storage such as Redis, SQLite, Postgres, or a streaming audit store.

