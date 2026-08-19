# PolicyAware Use Cases

PolicyAware is a Python AI firewall and policy-as-code control plane for LLM apps, RAG systems, MCP tools, and autonomous AI agents.

Use these guides when you want a direct answer to a developer search, plus copy-paste YAML and Python examples.

## AI Firewall And Zero-Trust Agent Governance

- [AI Firewall For LLM Agents](https://github.com/ktirupati/policyaware/blob/main/docs/use-cases/ai-firewall-for-llm-agents.md)
- [MCP Tool Permission Gateway](https://github.com/ktirupati/policyaware/blob/main/docs/use-cases/mcp-tool-permission-gateway.md)

These pages cover:

- how to stop autonomous agent runaway loops
- intercepting Model Context Protocol and MCP-style tools in Python
- deterministic local AI firewall behavior
- deny-by-default LLM gateway architecture

## AI GitOps And Policy-As-Code

- [Policy-As-Code For LLMs](https://github.com/ktirupati/policyaware/blob/main/docs/use-cases/policy-as-code-for-llms.md)
- [Centralized AI Policy Distribution](https://github.com/ktirupati/policyaware/blob/main/docs/use-cases/centralized-ai-policy-distribution.md)

These pages cover:

- centralized YAML policy distribution with HTTP, S3, GCS, and ADLS Gen2
- cryptographically pinned remote compliance policies
- GitHub repository scanning for AI security leaks
- fail-closed LLM security gateway patterns

## Data Protection And FinOps

- [PII Redaction Before LLM Calls](https://github.com/ktirupati/policyaware/blob/main/docs/use-cases/pii-redaction-before-llm.md)
- [LLM Token Budget And Cost Controls](https://github.com/ktirupati/policyaware/blob/main/docs/use-cases/llm-token-budget-cost-controls.md)
- [LLM Audit Logging And OpenTelemetry](https://github.com/ktirupati/policyaware/blob/main/docs/use-cases/llm-audit-logging-opentelemetry.md)

These pages cover:

- redacting PII and secrets before prompts leave infrastructure
- Python LLM token budget and rate limiting controls
- OpenTelemetry hookups for blocked AI actions

## Related Wiki Pages

- [Capabilities](Capabilities)
- [Comparison](Comparison)
- [Security Boundaries](Security-Boundaries)
- [Dynamic Policy Distribution](Dynamic-Policy-Distribution)
- [Policy Composition](Policy-Composition)
- [Local Code Scan](Local-Code-Scan)
