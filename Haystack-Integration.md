# Haystack Integration

PolicyAware can be used as an optional governance layer for Haystack-style RAG pipelines and agent workflows.

Haystack builds the orchestration pipeline. PolicyAware adds:

- query/prompt inspection
- PII, PHI, secrets, and sensitive-data redaction
- risk-tier classification
- deny, allow, conditional allow, and approval-required decisions
- RAG output leakage and citation checks
- MCP-style tool/action governance
- reason codes and audit-ready metadata

## Install

```bash
pip install policyaware
pip install "policyaware[haystack]"
```

The PolicyAware Haystack components expose Haystack-style `run(...)` methods and do not require Haystack at import time.

## APIs

| API | Purpose |
| --- | --- |
| `PolicyAwareInputComponent` | Inspect and optionally redact a query before retrieval, prompt building, or generation. |
| `PolicyAwareOutputComponent` | Evaluate generated RAG answers for leakage, citations, and policy consistency. |
| `PolicyAwareToolGovernanceComponent` | Govern Haystack agent tool calls by connector, action, role, arguments, and approval requirements. |

## Query Guard

```python
from policyaware.integrations.haystack import PolicyAwareInputComponent

guard = PolicyAwareInputComponent(config="policyaware.yaml")
result = guard.run(query="Summarize the policy for jane@example.com.")

print(result["decision"])
print(result["query"])
```

## Output Evaluation

```python
from policyaware.integrations.haystack import PolicyAwareOutputComponent

output_guard = PolicyAwareOutputComponent(config="policyaware.yaml")
result = output_guard.run(
    query="Summarize support policy.",
    answer="Support requests must cite the governing policy [policy-doc-1].",
)

print(result["allowed"])
print(result["policyaware"]["evals"])
```

## Tool Governance

```python
from policyaware.integrations.haystack import PolicyAwareToolGovernanceComponent

tool_guard = PolicyAwareToolGovernanceComponent(tool_policy="tool-governance.yaml")

decision = tool_guard.run(
    connector_id="github",
    action="create_pr",
    arguments={"repo": "ktirupati/policyaware", "title": "Update docs"},
)

print(decision["decision"])
print(decision["approval_required"])
```

## Example

See:

```text
examples/haystack-policyaware-rag-governance/
```

Run:

```bash
python rag_pipeline_demo.py
python tool_governance_demo.py
```

## Positioning

PolicyAware does not replace Haystack. It complements Haystack by acting as an external policy decision and governance layer for enterprise RAG and agent workflows.
