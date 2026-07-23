# PolicyAware AI Gateway

Add deny-by-default policy, PII redaction, tool governance, model routing, optional guardrails integrations, evaluation, audit traces, and local AI governance code scanning to LLM apps in minutes.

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
pip install "policyaware[nemo]"
pip install "policyaware[guardrails-ai]"
pip install "policyaware[full]"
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

## Start Here

- [Capabilities](Capabilities)
- [Copy-Paste Examples](Copy-Paste-Examples)
- [Comparison: PolicyAware vs guardrails vs AI gateway vs model router](Comparison)
- [SEO And Distribution](SEO-And-Distribution)
- [Feedback And Testimonials](Feedback-And-Testimonials)
- [Adoption And Impact](Adoption-And-Impact)
- [Contributing](Contributing)
- [Roadmap](Roadmap)
- [Ready-To-Use YAML](Ready-To-Use-YAML)
- [Local Code Scan](Local-Code-Scan)

## Capability Documentation

- [Data Protection](Data-Protection)
- [Policy Enforcement](Policy-Enforcement)
- [Gateway Orchestration](Gateway-Orchestration)
- [Risk Classification](Risk-Classification)
- [Model Routing and Providers](Model-Routing-and-Providers)
- [Tool Governance](Tool-Governance)
- [Evaluation](Evaluation)
- [Audit and Observability](Audit-and-Observability)
- [Guardrails Integrations](Guardrails-Integrations)
- [ML-Assisted Signals](ML-Assisted-Signals)
- [Local Code Scan](Local-Code-Scan)

## Local Code Scan

Scan a repository and generate governance reports for PII, PHI, secrets, direct LLM calls, provider routing gaps, MCP/tool governance, autonomous agents, RAG grounding, guardrails integration gaps, data residency, cost controls, policy YAML, configuration risks, and audit gaps.

```bash
policyaware scan . --format html,json,sarif,markdown
policyaware scan . --config examples/policyaware-scan.yaml --fail-on high
policyaware scan . --diff --diff-base origin/main
```

## Articles

- [PolicyAware vs Guardrails vs AI Gateways vs Model Routers](https://dev.to/ktirupati/policyaware-vs-guardrails-vs-ai-gateways-vs-model-routers-the-comparison-every-ai-engineer-needs-289p)
- [Build a Policy-Aware AI Gateway in Python](https://dev.to/ktirupati/build-a-policy-aware-ai-gateway-in-python-data-protection-policy-enforcement-with-policyaware-462h)
- [Stop Shipping AI Features Without Guardrails](https://medium.com/@krishna.k.tirupati/stop-shipping-ai-features-without-guardrails-build-safer-ai-apps-with-policyaware-8bfd8509e4fb)

## Author

Created and maintained by **Krishna Kishor Tirupati**.

Project links:

- PyPI: https://pypi.org/project/policyaware/
- GitHub: https://github.com/ktirupati/policyaware
- GitHub profile: https://github.com/ktirupati
- LinkedIn: https://www.linkedin.com/in/krishna-tirupati/
- GitHub Pages docs: https://ktirupati.github.io/policyaware/
- License: Apache-2.0

## Feedback And Testimonials

Using PolicyAware in a project, prototype, enterprise AI workflow, security review, or governance evaluation?

- Private structured feedback form: https://docs.google.com/forms/d/e/1FAIpQLSc2QcQydjXZ0YF9bbVSpudoM5y8noxIP5jU-acVmjlyvf6Slg/viewform
- Public GitHub Discussions: https://github.com/ktirupati/policyaware/discussions
- Testimonials and Show and Tell: https://github.com/ktirupati/policyaware/discussions/categories/show-and-tell

Please do not share secrets, private prompts, PHI, PII, customer data, or confidential internal details.
