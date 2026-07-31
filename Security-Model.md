# Security Model

PolicyAware is designed around deny-by-default governance, layered checks, explicit tool authorization, and audit-ready decisions.

## Security Boundary

| Layer | What PolicyAware Checks | Timing |
| --- | --- | --- |
| Request input | Prompt text, messages, user role, tenant, region, task type, risk, domain, autonomy, budget, and token context | Before model execution |
| Tool execution | Agent ID, connector name, action name, arguments, role, tenant, approval requirements, and budget/rate metadata | Before tool execution |
| Model output | Sensitive data leakage, citation requirements, policy consistency, and configured output guards | After model output |
| Repository code | PII, PHI, secrets, direct model calls, weak routing, missing tool governance, audit gaps, and configuration risks | Before deployment or during CI |

## Recommended Layers

1. Run `policyaware scan` in CI.
2. Validate YAML policy before deployment.
3. Use `Gateway.chat(...)` or middleware for enforceable request controls.
4. Use `ToolPolicyEngine` before MCP/tool calls.
5. Run runtime evaluation for output leakage and citations.
6. Write audit traces and evidence exports.
7. Require human approval for high-risk and regulated actions.

## Important Boundary

Callbacks observe framework execution and report governance results. Use `Gateway.chat(...)` or tool checks when PolicyAware must directly control execution.
