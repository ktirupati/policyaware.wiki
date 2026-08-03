# LangGraph Integration

PolicyAware supports LangGraph-style agent governance through `PolicyAwareNodeGuard`.

The integration is dependency-free because LangGraph nodes are ordinary Python callables.

## Install

```bash
pip install policyaware
```

## Guard A Node

```python
from policyaware import PolicyAwareNodeGuard

guard = PolicyAwareNodeGuard(config="policyaware.yaml", tool_policy="tool-governance.yaml")

def support_node(state):
    return {"messages": [{"role": "assistant", "content": "node result"}]}

guarded_support_node = guard.guard_node(support_node)
```

If PolicyAware denies the state, the wrapped node returns a state update with policy metadata and the node does not run.

## Tool Call Governance

```python
decision = guard.check_tool_call(
    agent_id="support_agent_1",
    connector_id="crm",
    action="update_customer",
    arguments={"customer_id": "cust_123"},
    user={"role": "support_agent"},
)

print(decision.decision.value)
print(decision.approval_required)
```

## Runnable Example

```text
examples/langgraph-agent-governance/
```
