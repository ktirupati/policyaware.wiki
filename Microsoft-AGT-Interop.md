# Microsoft AGT-Style Interop

PolicyAware can export policy, tool-governance, gateway, and audit decisions as Microsoft Agent Governance Toolkit-style evidence JSON.

This is useful when an enterprise wants PolicyAware to remain the vendor-neutral AI gateway while also producing structured governance evidence for downstream agent security, audit, or review workflows.

Important: this is a dependency-free PolicyAware interop schema. It is not an official Microsoft-owned wire contract.

## Install

```bash
pip install policyaware
```

No extra dependency is required.

## Tool Governance YAML

```yaml
default: deny

connectors:
  - id: crm
    description: CRM connector used by an enterprise support agent.
    actions:
      read_customer:
        effect: allow
        when:
          user.role_in: ["support_agent", "manager"]

      update_customer:
        effect: require_approval
        when:
          user.role_in: ["support_agent", "manager"]

      delete_customer:
        effect: deny
        when:
          user.role_in: ["support_agent", "manager"]
```

## Python Example

```python
from policyaware import ToolCallRequest, ToolPolicyEngine
from policyaware.integrations.microsoft_agt import to_agt_tool_evidence

engine = ToolPolicyEngine.from_file("tool-governance.yaml")

request = ToolCallRequest(
    agent_id="support_agent_1",
    connector_id="crm",
    action="update_customer",
    arguments={"customer_id": "cust_123", "field": "email"},
    tenant="acme",
    user={"id": "u_123", "role": "support_agent"},
    context={"region": "us", "risk": "medium"},
)

decision = engine.decide(request)
evidence = to_agt_tool_evidence(
    decision,
    agent_id=request.agent_id,
    tenant=request.tenant,
    user=request.user,
    context=request.context,
    arguments=request.arguments,
)

print(evidence["decision"])
print(evidence["policyaware_decision"])
print(evidence["enforcement"]["approval_required"])
```

Expected output:

```text
review
require_approval
True
```

## APIs

| API | Purpose |
| --- | --- |
| `to_agt_decision(decision)` | Converts a `PolicyDecision` or `ToolDecision` into AGT-style evidence JSON. |
| `to_agt_tool_evidence(decision, ...)` | Adds agent, tenant, user, connector, action, arguments, limits, and approval context. |
| `to_agt_gateway_evidence(response)` | Converts a full `GatewayResponse` into request/model/risk/eval evidence. |
| `to_agt_audit_evidence(trace)` | Converts an `AuditTrace` or audit-trace dictionary into evidence JSON. |

## Runnable Example

See:

```text
examples/microsoft-agt-interop/
```
