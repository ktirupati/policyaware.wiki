# Integration Recommender

PolicyAware includes an explainable integration recommender that scans a project and combines detected code signals with optional user hints.

It is rules-based, local, and deterministic. It does not call an LLM or upload project files.

## CLI

```bash
policyaware integrations recommend .
policyaware integrations recommend . --use-case rag --framework haystack --needs "citations pii audit"
policyaware integrations recommend . --json
policyaware integrations recommend . --html integration-report.html
```

## Python

```python
from policyaware import IntegrationRecommender

report = IntegrationRecommender().recommend(
    ".",
    use_case="agent",
    framework="langgraph",
    needs="pii audit tools",
)

print(report.best.name)
print(report.best.confidence)
print(report.best.reasons)
```

## Signals

| Signal | Examples |
| --- | --- |
| Framework imports | FastAPI, LangChain, LangGraph, LlamaIndex, Haystack |
| RAG patterns | retriever, vector store, embeddings, citations, grounding |
| Agent patterns | tool calls, `bind_tools`, planners, executors |
| Privacy needs | PII, PHI, HIPAA, patient, SSN, API key |
| Audit needs | audit, evidence, traces, OpenTelemetry, Prometheus |
| Provider needs | Azure OpenAI, Anthropic, Bedrock, Vertex AI, Ollama, vLLM |

## Example Recommendation

```json
{
  "name": "LangGraph agent node guard",
  "confidence": 0.95,
  "install": "pip install policyaware",
  "example": "examples/langgraph-agent-governance",
  "reasons": [
    "Detected LangGraph StateGraph/ToolNode patterns.",
    "Detected agent/tool execution patterns."
  ]
}
```
