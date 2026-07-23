# Copy-Paste Examples

These examples are small runnable folders designed for developers searching for practical PolicyAware integration patterns. Each example includes a `README.md`, runnable Python, YAML policy, and captured terminal output.

## Core Examples

| Example | What It Shows | Link |
| --- | --- | --- |
| FastAPI LLM Policy Middleware | Protect a FastAPI `/chat` endpoint with policy checks before model execution. | https://github.com/ktirupati/policyaware/tree/main/examples/fastapi-llm-policy-middleware |
| LangChain Policy Guardrails | Wrap a chain-style LLM call with deny-by-default policy, PII redaction, and secret blocking. | https://github.com/ktirupati/policyaware/tree/main/examples/langchain-policy-guardrails |
| MCP Tool Permission Gateway | Govern connector-level and action-level tool permissions for agent workflows. | https://github.com/ktirupati/policyaware/tree/main/examples/mcp-tool-permission-gateway |

## Governance Examples

| Example | What It Shows | Link |
| --- | --- | --- |
| PII Redaction Policy | Inspect and redact sensitive text before model execution. | https://github.com/ktirupati/policyaware/tree/main/examples/pii-redaction-policy |
| Regulated RAG Assistant | Require citations and stricter controls for healthcare-style RAG. | https://github.com/ktirupati/policyaware/tree/main/examples/regulated-rag-assistant |
| Provider Routing By Risk | Route public-safe requests to low-cost models and high-risk requests to approved models. | https://github.com/ktirupati/policyaware/tree/main/examples/provider-routing-by-risk |
| Audit Trace Viewer | Write audit traces and generate a local HTML trace viewer. | https://github.com/ktirupati/policyaware/tree/main/examples/audit-trace-viewer |
| Approval Workflow Hooks | Send high-risk requests to approval instead of calling a model. | https://github.com/ktirupati/policyaware/tree/main/examples/approval-workflow-hooks |
| Full-Stack Guardrails | Orchestrate custom guards, NeMo Guardrails, or Guardrails AI through PolicyAware input/output hooks. | https://github.com/ktirupati/policyaware/tree/main/examples/full-stack-guardrails |
| Local Code Scan | Scan local AI app code and generate HTML, JSON, SARIF, and Markdown governance reports. | https://github.com/ktirupati/policyaware/blob/main/docs/local-code-scan.md |

## Recommended First Run

```bash
pip install policyaware
cd examples/pii-redaction-policy
python demo.py
```

Expected output:

```text
contains_pii=True
categories=email, phone
redacted=Contact [REDACTED_EMAIL] or [REDACTED_PHONE] about claim ACME-42.
gateway_decision=conditional_allow
gateway_actions=redact
```

## Local Code Scan Example

```bash
policyaware scan . --config examples/policyaware-scan.yaml --format html,json,sarif,markdown
policyaware scan . --diff --diff-base origin/main --fail-on high
```

Outputs:

```text
policyaware-scan-report.html
policyaware-scan-report.json
policyaware-scan-report.sarif
policyaware-scan-report.md
```

## Full-Stack Guardrails Example

```bash
cd examples/full-stack-guardrails
python demo.py
```

Expected output:

```text
decision=allow
content=validated output
input_guard=demo_guard
output_guard=demo_guard
```

Inspect guards declared in YAML:

```bash
policyaware guards list examples/full-stack-guardrails/policy.yaml
```

## Why These Examples Matter

They show how PolicyAware fits into common developer searches:

- FastAPI LLM policy middleware
- LangChain policy guardrails
- MCP tool permission gateway
- PII redaction before LLM calls
- regulated RAG governance
- risk-based model routing
- audit trace viewer
- approval workflow hooks
- full-stack guardrails orchestration
- local AI governance code scan
