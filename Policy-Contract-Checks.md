# Policy Contract Checks

PolicyAware includes contract checks to prevent drift between MCP/tool governance YAML and Python tool implementations.

## CLI

```bash
policyaware contract check ./src --policy tool-governance.yaml
policyaware contract check ./src --policy tool-governance.yaml --json
policyaware contract export ./src --out policyaware-tool-contracts.json
```

Runnable repo example:

```bash
policyaware contract check examples/policy-contract-checks --policy examples/policy-contract-checks/tool-governance.yaml
```

## What It Detects

| Check | Example |
| --- | --- |
| Missing implementation | YAML has `github.create_pr`, but no matching Python function exists. |
| Stale argument reference | YAML references `arguments.customer_id`, but Python accepts `account_id`. |
| Matching contract | YAML connector/action and referenced arguments match a Python function signature. |

## Naming

The checker maps YAML connector/actions to Python functions using:

```text
<action>
<connector>_<action>
<connector>__<action>
```

Example:

```python
def crm_update_customer(customer_id: str):
    ...
```

matches:

```yaml
connectors:
  - id: crm
    actions:
      update_customer:
        when:
          arguments.customer_id: "cust_123"
```

## CI Gate

```bash
policyaware policy validate tool-governance.yaml
policyaware contract check ./src --policy tool-governance.yaml --fail-on high
policyaware scan ./src --format html,json,sarif,markdown --fail-on high
```

Copy the repository template from:

```text
examples/ci/policyaware-contract-check.yml
```

This makes YAML/tool drift visible during pull requests, especially when engineers rename tool parameters or add new agent actions.
