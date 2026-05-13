# PolicyAware AI Gateway

PolicyAware AI Gateway is an open-source governance and control plane for enterprise LLM, RAG, AI agent, and MCP-style tool workflows.

It enforces organizational, security, privacy, compliance, cost, routing, and tool-use policies before requests reach models or tools, then evaluates outputs for safety, quality, compliance, and auditability.

## Install

```bash
pip install policyaware
```

Upgrade:

```bash
pip install --upgrade policyaware
```

Optional ML/provider extras:

```bash
pip install "policyaware[presidio]"
pip install "policyaware[ml]"
pip install "policyaware[onnx]"
pip install "policyaware[providers]"
```

## Minimal Example

```python
from policyaware import Gateway, GatewayRequest

gateway = Gateway.from_policy_file("examples/policies/basic.yaml")

response = gateway.chat(
    GatewayRequest(
        tenant="acme",
        app="claims-assistant",
        user={"id": "u_123", "role": "claims_adjuster"},
        context={"region": "us", "task_type": "summarization", "risk": "low"},
        messages=[{"role": "user", "content": "Summarize claim ACME-42."}],
    )
)

print(response.content)
print(response.policy.decision)
print(response.policy.reason_codes)
print(response.trace_id)
```

## Capability Documentation

Start here: [Capabilities](Capabilities)

- [Data Protection](Data-Protection)
- [Policy Enforcement](Policy-Enforcement)
- [Gateway Orchestration](Gateway-Orchestration)
- [Risk Classification](Risk-Classification)
- [Model Routing and Providers](Model-Routing-and-Providers)
- [Tool Governance](Tool-Governance)
- [Evaluation](Evaluation)
- [Audit and Observability](Audit-and-Observability)
- [ML-Assisted Signals](ML-Assisted-Signals)
- [Ready-To-Use YAML](Ready-To-Use-YAML)

## Additional Guides

- [Installation](Installation)
- [Quick Start](Quick-Start)
- [Architecture](Architecture)
- [CLI Reference](CLI-Reference)
- [ML Integrations](ML-Integrations)
- [Provider Adapter Examples](Provider-Adapter-Examples)
- [YAML Policy Templates](YAML-Policy-Templates)

## Project Links

- PyPI: https://pypi.org/project/policyaware/
- GitHub: https://github.com/ktirupati/policyaware
- GitHub Pages docs: https://ktirupati.github.io/policyaware/
- License: Apache-2.0
