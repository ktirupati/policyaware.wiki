# Quick Start

## 1. Create A Policy

Generate a starter policy:

```bash
policyaware init
policyaware policy validate policyaware.yaml
```

Or create one manually:

```yaml
id: basic_enterprise_policy
default: deny

rules:
  - name: block_secrets
    effect: deny
    when:
      data.contains_secrets: true

  - name: allow_low_medium_risk_enterprise_users
    effect: allow
    when:
      user.role_in: ["support_agent", "claims_adjuster", "developer", "privacy_admin"]
      request.risk_in: ["low", "medium"]
      request.region: "us"

  - name: redact_pii_for_non_privileged_users
    effect: transform
    action: redact
    when:
      data.contains_pii: true
      user.role_not_in: ["privacy_admin", "compliance_officer"]

  - name: require_approval_for_high_risk
    effect: require_approval
    when:
      risk.tier_in: ["high", "critical"]
```

If multiple teams own different policy layers, compose them before runtime:

```bash
policyaware policy compose-check examples/policy-composition/policy-stack-safe.yaml
policyaware policy compose examples/policy-composition/policy-stack-safe.yaml \
  --out policyaware.composed.yaml
policyaware policy validate policyaware.composed.yaml
```

Then load the composed policy:

```python
from policyaware import Gateway

gateway = Gateway.from_policy_file("policyaware.composed.yaml")
```

## 2. Call The Gateway

```python
from policyaware import Gateway, GatewayRequest

gateway = Gateway.from_policy_file("examples/policies/basic.yaml")

request = GatewayRequest(
    tenant="acme",
    app="support-copilot",
    user={"id": "u_100", "role": "support_agent"},
    context={"region": "us", "risk": "low", "task_type": "support"},
    messages=[{"role": "user", "content": "Email jane@example.com about the open case."}],
)

response = gateway.chat(request)

print("content:", response.content)
print("decision:", response.policy.decision)
print("actions:", response.policy.actions)
print("reason codes:", response.policy.reason_codes)
print("trace:", response.trace_id)
```

Expected behavior:

- PII is detected.
- The request is conditionally allowed.
- Redaction is applied before the request reaches the model provider.
- A trace is written for audit review.

## 3. Deny Secret Leakage

```python
request = GatewayRequest(
    tenant="acme",
    app="code-assistant",
    user={"id": "dev_1", "role": "developer"},
    context={"region": "us", "risk": "low", "task_type": "code_assistant"},
    messages=[{"role": "user", "content": "Use secret_api_key_abcdefghijklmnop in deployment."}],
)

response = gateway.chat(request)

print(response.policy.decision)
print(response.policy.reason_codes)
print(response.content)
```

Expected behavior:

- Secret-like content is detected.
- Policy decision is `deny`.
- Model execution is blocked.
- Response content is empty.

## 4. Require Approval For High Risk

```python
request = GatewayRequest(
    tenant="acme",
    app="finance-agent",
    user={"id": "u_200", "role": "analyst"},
    context={"region": "us", "risk": "high", "task_type": "external_action"},
    messages=[{"role": "user", "content": "Send the payment adjustment to the vendor."}],
)

response = gateway.chat(request)

print(response.policy.decision)
print(response.metadata.get("approval"))
```

Expected behavior:

- High-risk request is classified.
- Approval is required before model/tool execution.
- Approval metadata is attached to the response.

## 5. Scan Local AI Code

Run a fast local governance scan:

```bash
policyaware scan . --out policyaware-scan-report.html
```

Generate all report formats:

```bash
policyaware scan . --format html,json,sarif,markdown
```

Use scan config:

```bash
policyaware scan . --config examples/policyaware-scan.yaml --fail-on high
```

Scan only changed files in a pull request:

```bash
policyaware scan . --diff --diff-base origin/main
```

The scan report checks for PII, PHI, secrets, direct LLM calls, provider routing gaps, MCP/tool governance, autonomous agents, RAG grounding, data residency, cost controls, policy YAML issues, configuration risks, and audit gaps.

## 6. Add Optional Guardrails Integrations

Use PolicyAware as the control plane and attach NeMo Guardrails, Guardrails AI, or your own internal validator as adapter modules.

Install optional extras:

```bash
pip install "policyaware[nemo]"
pip install "policyaware[guardrails-ai]"
```

Policy YAML:

```yaml
id: full_stack_guardrails_policy
schema_version: "0.2"
default: deny

guards:
  input:
    - name: demo_guard
      custom: true
      when:
        request.task_type: support
  output:
    - name: demo_guard
      custom: true
      when:
        request.task_type: support

rules:
  - name: allow_low_risk_support
    effect: allow
    when:
      user.role: support_agent
      request.risk: low
```

Python:

```python
from policyaware import Gateway, GatewayRequest, GuardrailResult, PolicyEngine


class DemoGuard:
    name = "demo_guard"

    def inspect_input(self, request):
        return GuardrailResult(name=self.name)

    def inspect_output(self, request, output_text):
        return GuardrailResult(name=self.name, transformed_text="validated output")


gateway = Gateway(
    policy_engine=PolicyEngine.from_file("policy.yaml"),
    guard_registry={"demo_guard": DemoGuard()},
)

response = gateway.chat(
    GatewayRequest(
        tenant="acme",
        app="support-copilot",
        user={"id": "u_100", "role": "support_agent"},
        context={"region": "us", "risk": "low", "task_type": "support"},
        messages=[{"role": "user", "content": "Create a safe response."}],
    )
)

print(response.content)
print(response.metadata["guardrails"])
```

More detail: [Guardrails Integrations](Guardrails-Integrations).
