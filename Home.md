# PolicyAware AI Gateway & Agent Control Plane

Add deny-by-default policy, PII redaction, MCP tool governance, model routing, optional guardrails integrations, evaluation, local AI governance code scanning, and audit traces to LLM apps in minutes.

PolicyAware is an open-source AI control plane and security gateway for governed LLM applications, RAG pipelines, MCP-style tools, and autonomous AI agents.

Distributed as a lightweight Python package (`pip install policyaware`), it helps teams inspect prompts, request context, tool calls, model routing decisions, outputs, local code, and audit traces before AI workflows move into production.

Unlike basic content filters that only check text strings, PolicyAware provides policy-aware governance across requests, tools, models, evaluations, and local code scans.

## Enterprise Core Capabilities

### Agent Control Plane And MCP Governance

- Action-level tool governance for connector names, action names, arguments, user role, tenant, region, and approval requirements.
- Deny-by-default MCP-style tool policies that block unauthorized or destructive actions unless explicitly allowed.

### Multi-Engine Security And Guardrail Orchestration

- Unified governance pipeline for data protection, YAML policy enforcement, risk classification, model routing, guardrail adapters, evaluation, and audit logging.
- Optional integrations for Microsoft Presidio, ProtectAI/Transformers-based classifiers, NVIDIA NeMo Guardrails, and Guardrails AI adapters.

### Cost-Aware Runtime Routing And FinOps Controls

- Policy-based model routing across local and external model providers by task type, risk, region, provider availability, cost, quality, and policy constraints.
- Token, budget, and risk-aware limits to help reduce runaway agent loops and uncontrolled model usage.

### Observability, Audit, And Local Code Scanning

- Audit-ready traces with policy decisions, risk tiers, reason codes, model choices, evaluation scores, token estimates, and request/response snapshots.
- Prometheus-style and OpenTelemetry-shaped exports for monitoring and compliance workflows.
- Performance runtime diagnostics, semantic governance telemetry, and visual policy simulator reports for debugging policy decisions.
- `policyaware scan` reports for PII, PHI, secrets, direct LLM calls, missing tool governance, weak routing controls, audit gaps, and configuration risks.
- Adaptive governance helpers for policy suggestion, synthetic redaction, safe rewrite, plan preflight, and shadow AI scan signals.
- Enterprise structural layers for jury consensus, retrieval-hook defense, tamper-evident audit chains, and token/cost/tool circuit breakers.
- Edge and policy intelligence for air-gapped readiness, cross-framework policy translation, drift canaries, and fairness monitoring.
- First-class MCP JSON-RPC policy proxy for connector/action isolation before MCP server execution.

## Install

```bash
pip install policyaware
policyaware init
policyaware policy validate policyaware.yaml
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
- [Branding](https://github.com/ktirupati/policyaware/blob/main/docs/branding.md)
- [Coding-Agent Integrations](https://github.com/ktirupati/policyaware/tree/main/integrations)
- [Use Cases](Use-Cases)
- [Copy-Paste Examples](Copy-Paste-Examples)
- [Usage Modes](Usage-Modes)
- [Integration Strategy](Integration-Strategy)
- [Integration Recommender](Integration-Recommender)
- [CLI Usability](CLI-Usability)
- [Policy Packs](Policy-Packs)
- [Policy Composition](Policy-Composition)
- [Policy Contract Checks](Policy-Contract-Checks)
- [Adaptive Governance](Adaptive-Governance)
- [Enterprise Structural Layers](Enterprise-Structural-Layers)
- [Edge And Policy Intelligence](Edge-And-Policy-Intelligence)
- [Security Boundaries](Security-Boundaries)
- [Dynamic Policy Distribution](Dynamic-Policy-Distribution)
- [Stateful Session Governance](Stateful-Session-Governance)
- [Enterprise Hardening](Enterprise-Hardening)
- [Policy Rollout And Trace Correlation](Policy-Rollout-And-Trace-Correlation)
- [HTTP Sidecar Gateway](HTTP-Sidecar-Gateway)
- [Observability Templates](Observability-Templates)
- [Performance, Telemetry, And Visual Simulation](Performance-Telemetry-And-Visual-Simulation)
- [Enterprise Readiness](Enterprise-Readiness)
- [Limitations And Scope](Limitations-And-Scope)
- [Security Model](Security-Model)
- [Security Boundaries](Security-Boundaries)
- [Examples Matrix](Examples-Matrix)
- [Compatibility](Compatibility)
- [Comparison: PolicyAware vs guardrails vs AI gateway vs model router](Comparison)
- [SEO And Distribution](SEO-And-Distribution)
- [Feedback And Testimonials](Feedback-And-Testimonials)
- [Adoption And Impact](Adoption-And-Impact)
- [Contributing](Contributing)
- [Roadmap](Roadmap)
- [Ready-To-Use YAML](Ready-To-Use-YAML)
- [Local Code Scan](Local-Code-Scan)
- [Benchmarks](Benchmarks)

## Capability Documentation

- [Data Protection](Data-Protection)
- [Policy Enforcement](Policy-Enforcement)
- [Gateway Orchestration](Gateway-Orchestration)
- [Risk Classification](Risk-Classification)
- [Policy Composition](Policy-Composition)
- [Model Routing and Providers](Model-Routing-and-Providers)
- [Tool Governance](Tool-Governance)
- [MCP Policy Proxy](MCP-Policy-Proxy)
- [Evaluation](Evaluation)
- [Audit and Observability](Audit-and-Observability)
- [Performance, Telemetry, And Visual Simulation](Performance-Telemetry-And-Visual-Simulation)
- [Guardrails Integrations](Guardrails-Integrations)
- [LangChain And LlamaIndex Callback Integrations](Framework-Callbacks)
- [LangGraph Integration](LangGraph-Integration)
- [Haystack Integration](Haystack-Integration)
- [Microsoft AGT-Style Interop](Microsoft-AGT-Interop)
- [ML-Assisted Signals](ML-Assisted-Signals)
- [Local Code Scan](Local-Code-Scan)

## Local Code Scan

Scan a repository and generate governance reports for PII, PHI, secrets, direct LLM calls, provider routing gaps, MCP/tool governance, autonomous agents, RAG grounding, guardrails integration gaps, data residency, cost controls, policy YAML, configuration risks, and audit gaps.

```bash
policyaware scan . --format html,json,sarif,markdown
policyaware scan . --config examples/policyaware-scan.yaml --fail-on high
policyaware scan . --diff --diff-base origin/main
policyaware policy suggest . --out policyaware.generated.yaml
policyaware plan check agent-plan.yaml --fail-on high
policyaware protect synthesize "Email jane@example.com or call 212-555-7890"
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
