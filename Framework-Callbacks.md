# LangChain And LlamaIndex Callback Integrations

PolicyAware includes lightweight callback handlers for existing LangChain-style and LlamaIndex-style LLM pipelines.

Use these callbacks when your application already owns model execution, but you want PolicyAware to capture prompts, aggregate streamed tokens, apply policy, classify risk, detect sensitive output leakage, run runtime evals, and return a machine-readable governance result.

## Install

```bash
pip install policyaware
```

No LangChain or LlamaIndex dependency is required by the base PolicyAware package. The handlers are duck-typed so they can be passed into framework callback flows without forcing heavy optional installs.

## LangChain Callback

```python
from policyaware.integrations.langchain import PolicyAwareCallbackHandler

policyaware_callback = PolicyAwareCallbackHandler(config="policyaware.yaml")

response = chain.invoke(
    {"question": "Summarize this customer ticket."},
    config={"callbacks": [policyaware_callback]},
)

result = policyaware_callback.last_result
print(result.policy_decision.decision)
print(result.risk.tier)
print(result.output_findings.contains_sensitive)
```

## Streaming Example

```python
from policyaware.integrations.langchain import PolicyAwareCallbackHandler

handler = PolicyAwareCallbackHandler(
    config="policyaware.yaml",
    tenant="acme",
    user={"id": "u_123", "role": "support_agent"},
    context={"region": "us", "risk": "low", "task_type": "support_chat"},
)

handler.on_llm_start(prompts=["Email jane@example.com with the ticket summary."])

for token in ["Safe ", "summary ", "without ", "private ", "data."]:
    handler.on_llm_new_token(token)

result = handler.on_llm_end()
print(result.to_dict())
```

## LlamaIndex Callback

```python
from policyaware.integrations.llamaindex import PolicyAwareCallbackHandler

handler = PolicyAwareCallbackHandler(config="policyaware.yaml")
handler.on_event_start(payload={"query_str": "Answer with citations from policy documents."})
handler.on_llm_new_token("The policy requires citation review [doc-1].")
result = handler.on_event_end(payload={})

print(result.policy_decision.decision)
print([check.name for check in result.evals])
```

The LlamaIndex callback defaults to RAG-style evaluation context:

```python
{"region": "us", "task_type": "rag_answer", "risk": "low", "require_citations": True}
```

## Result Object

`PolicyAwareCallbackResult` includes:

| Field | Meaning |
| --- | --- |
| `prompt_text` | Captured prompt/query/messages as text. |
| `output_text` | Aggregated generated output. |
| `policy_decision` | Allow, deny, conditional allow, or approval decision. |
| `risk` | Risk tier, score, factors, and reason codes. |
| `input_findings` | PII, PHI, secrets, and sensitive-data findings for the prompt. |
| `output_findings` | Sensitive-data findings for the model response. |
| `evals` | Runtime eval results such as leakage and citation checks. |
| `input_tokens` | Estimated prompt tokens. |
| `output_tokens` | Estimated response tokens. |
| `allowed` | Convenience boolean for allow or conditional allow. |
| `to_dict()` | JSON-ready result for logs, dashboards, or audit records. |

## When To Use Callbacks vs Gateway

Use callbacks when:

- you already have a LangChain or LlamaIndex application
- you want governance telemetry without changing model execution
- you need streamed-token aggregation
- you want output leakage and citation checks after generation

Use `Gateway.chat(...)` when:

- PolicyAware should directly control provider routing
- requests should be blocked before model execution
- audit trace recording must be part of the execution path
- model routing, approval, and output guardrails should be centrally enforced
