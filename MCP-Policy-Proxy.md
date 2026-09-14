# MCP Policy Proxy

PolicyAware includes a first-class MCP JSON-RPC policy proxy core.

Use it between an MCP client such as Claude Desktop, Cursor, LangGraph, or a custom agent host and MCP servers that expose filesystem, Git, database, or enterprise API tools.

## What It Does

- Inspects MCP `tools/call` JSON-RPC requests.
- Maps tool names to connector/action policies.
- Applies PolicyAware YAML rules before execution.
- Redacts sensitive argument values in allowed requests.
- Blocks denied or approval-required requests with structured JSON-RPC errors.
- Passes through non-tool MCP messages such as `initialize`.

## Python Example

```python
from policyaware import MCPPolicyProxy

proxy = MCPPolicyProxy.from_policy_file(
    "examples/policies/tool-governance.yaml",
    connector_id="github",
    agent_id="claude_desktop",
    user={"id": "u_123", "role": "developer"},
)

result = proxy.evaluate(
    {
        "jsonrpc": "2.0",
        "id": 1,
        "method": "tools/call",
        "params": {
            "name": "read_file",
            "arguments": {"path": "README.md", "query": "email jane@example.com"},
        },
    }
)

if result.allowed:
    safe_request = result.request
else:
    blocked_response = result.response
```

## CLI

```bash
policyaware mcp check examples/policies/tool-governance.yaml mcp-request.json
```

## Live Stdio Proxy

```bash
policyaware mcp proxy policyaware.yaml \
  --connector filesystem \
  --agent claude_desktop \
  --role developer \
  --server-command "python filesystem_mcp_server.py"
```

The proxy starts the real MCP server command, reads JSON-RPC messages from stdin, evaluates client requests, forwards sanitized allowed requests, and returns JSON-RPC policy errors for denied or approval-required calls.

Example MCP client configuration pattern:

```json
{
  "mcpServers": {
    "filesystem-policyaware": {
      "command": "policyaware",
      "args": [
        "mcp",
        "proxy",
        "policyaware.yaml",
        "--connector",
        "filesystem",
        "--server-command",
        "python filesystem_mcp_server.py"
      ]
    }
  }
}
```

## Tool Name Mapping

- `filesystem.read_file` maps to connector `filesystem`, action `read_file`.
- `github/create_pr` maps to connector `github`, action `create_pr`.
- `read_file` with `connector_id="filesystem"` maps to connector `filesystem`, action `read_file`.

## YAML Example

```yaml
id: mcp_proxy_policy
schema_version: "0.2"
default: deny

connectors:
  - id: filesystem
    type: mcp
    actions:
      read_file:
        effect: allow
        risk: low
        side_effect: none
        when:
          user.role_in: [developer, security_engineer]
      write_file:
        effect: require_approval
        risk: high
        side_effect: write
        when:
          user.role_in: [developer]
      delete_file:
        effect: deny
        risk: critical
        side_effect: delete
```

## Recommended Pattern

1. Keep MCP policy deny-by-default.
2. Require approval for write, delete, deploy, payment, and permission-changing actions.
3. Deny destructive actions by default.
4. Redact PII/PHI in allowed argument payloads before forwarding.
5. Log `MCPProxyResult` to audit and telemetry.
