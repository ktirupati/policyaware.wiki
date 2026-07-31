# Examples Matrix

| Use Case | Folder Or Doc | Command | What It Proves |
| --- | --- | --- | --- |
| FastAPI LLM policy middleware | `examples/fastapi-llm-policy-middleware` | `python app.py` | Protect an API endpoint before an LLM request reaches a provider. |
| LangChain policy guardrails | `examples/langchain-policy-guardrails` | `python chain_demo.py` | Apply PolicyAware decisions around chain-style LLM calls. |
| LangChain/LlamaIndex callbacks | `Framework-Callbacks` | Copy the callback sample | Capture streamed tokens, policy result, leakage, evals, and token counts. |
| MCP tool permission gateway | `examples/mcp-tool-permission-gateway` | `python tool_gateway_demo.py` | Govern connector/action permissions. |
| PII redaction policy | `examples/pii-redaction-policy` | `python pii_demo.py` | Detect and redact sensitive text before model execution. |
| Regulated RAG assistant | `examples/regulated-rag-assistant` | `python rag_demo.py` | Require citations and stricter controls for regulated answers. |
| Provider routing by risk | `examples/provider-routing-by-risk` | `python routing_demo.py` | Route by risk, region, provider policy, cost, and availability. |
| Audit trace viewer | `examples/audit-trace-viewer` | `python trace_demo.py` | Write traces and generate a local HTML trace viewer. |
| Local code scan | `Local-Code-Scan` | `policyaware scan ./my-ai-app --format html,json,sarif,markdown` | Scan a repository for AI governance and compliance gaps. |

## Recommended First Path

1. Install with `pip install policyaware`.
2. Run `policyaware init`.
3. Validate the generated policy.
4. Run `policyaware scan ./my-ai-app`.
5. Try `Gateway.chat(...)`.
6. Add tool governance or callbacks depending on your app architecture.
