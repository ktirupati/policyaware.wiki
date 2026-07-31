# When To Use Gateway, Callback, Tool Governance, Or Scan

PolicyAware has multiple entry points because AI governance happens at multiple layers.

| Use Case | Recommended Entry Point | Why |
| --- | --- | --- |
| Full model request control, routing, eval, and audit | `Gateway.chat(...)` | Full request lifecycle control |
| Existing LangChain app telemetry | `PolicyAwareCallbackHandler` | Observes prompt/output without changing the model call |
| Existing LlamaIndex RAG app checks | `PolicyAwareCallbackHandler` | Aggregates streamed output and runs citation/leakage checks |
| MCP-style connector/action permissions | `ToolPolicyEngine.check(...)` | Connector/action governance before execution |
| Pre-deployment repository governance scan | `policyaware scan ./app` | Fast local governance and compliance scan |
| YAML policy unit testing | `PolicyEngine.decide(...)` | Pure policy-as-code testing |
| Simple PII/PHI/secrets string check | `DataProtectionEngine.inspect(...)` | Lightweight data protection check |

## Gateway Mode

```python
from policyaware import Gateway, GatewayRequest

gateway = Gateway.from_policy_file("policyaware.yaml")

response = gateway.chat(
    GatewayRequest(
        tenant="acme",
        app="support-copilot",
        user={"id": "u_123", "role": "support_agent"},
        context={"region": "us", "risk": "low", "task_type": "support"},
        messages=[{"role": "user", "content": "Summarize this ticket."}],
    )
)

print(response.policy.decision)
print(response.trace_id)
```

## Callback Mode

```python
from policyaware.integrations.langchain import PolicyAwareCallbackHandler

callback = PolicyAwareCallbackHandler(config="policyaware.yaml")
response = chain.invoke({"question": "Summarize this ticket."}, config={"callbacks": [callback]})

print(callback.last_result.to_dict())
```

## Tool Governance Mode

```python
from policyaware import ToolCallRequest, ToolPolicyEngine

engine = ToolPolicyEngine.from_file("examples/policies/tool-governance.yaml")
decision = engine.check(
    ToolCallRequest(
        agent_id="code_assistant",
        connector_id="github",
        action="create_pr",
        user={"role": "developer"},
        context={"risk": "medium", "region": "us"},
    )
)

print(decision.decision)
```

## Scan Mode

```bash
policyaware scan ./my-ai-app --format html,json,sarif,markdown
policyaware scan ./my-ai-app --config examples/policyaware-scan.yaml --fail-on high
```
