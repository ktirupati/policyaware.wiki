# Adaptive Governance

PolicyAware includes lightweight adaptive governance features that go beyond simple allow/deny checks while staying deterministic, auditable, and safe for enterprise adoption.

These features are local and rules-based in the base package. They do not call external models, install heavy ML dependencies, or execute project code.

## Feature Map

| Feature | Purpose | API / CLI |
| --- | --- | --- |
| Policy suggestion | Generate conservative starter YAML from repository scan findings | `PolicySuggester`, `policyaware policy suggest` |
| Synthetic redaction | Replace sensitive values with useful fake values instead of `[REDACTED]` | `DataProtectionEngine.synthesize`, `policyaware protect synthesize` |
| Safe rewrite | Return an auditable state patch that nudges risky agent flows to read-only, approval-first execution | `safe_rewrite`, `PolicyDecision.state_mutation` |
| Plan preflight | Check a proposed multi-step agent plan before the first real tool call | `PlanPreflightChecker`, `policyaware plan check` |
| Shadow AI scan signals | Detect dynamic installs, subprocess execution, dynamic imports, and runtime tool registration | `policyaware scan` |

## Generate A Policy From A Repository

```bash
policyaware policy suggest . --out policyaware.generated.yaml --profile baseline
policyaware policy validate policyaware.generated.yaml
```

Profiles:

```bash
policyaware policy suggest . --profile baseline
policyaware policy suggest . --profile soc2
policyaware policy suggest . --profile hipaa
policyaware policy suggest . --profile gdpr
```

Python:

```python
from pathlib import Path
from policyaware import PolicySuggester

suggestion = PolicySuggester().suggest(Path("."))

print(suggestion.to_yaml())
print(suggestion.rationale)
print(suggestion.source_report.category_counts)
```

## Synthetic Redaction

```python
from policyaware import DataProtectionEngine

engine = DataProtectionEngine()
result = engine.synthesize("Email krishna@example.com or call 212-555-7890.")

print(result.synthetic_text)
print(result.synthetic_map)
```

CLI:

```bash
policyaware protect synthesize "Email jane@example.com or call 212-555-7890"
policyaware protect synthesize "Email jane@example.com" --json
```

Keep the reversible map inside your trusted application boundary. Do not send the map to external model providers.

## Safe Rewrite

```yaml
id: adaptive_safe_rewrite
default: deny

rules:
  - name: safe_rewrite_risky_tool_trajectory
    effect: transform
    action: safe_rewrite
    when:
      request.action_type_in: ["delete", "deploy", "payment", "refund"]

  - name: allow_developers
    effect: allow
    when:
      user.role: developer
```

When this transform matches with an allow rule, `PolicyDecision.state_mutation` contains rewritten messages and instructions that tell the agent to continue in read-only mode until approval is granted.

## Plan Preflight

Example plan:

```yaml
steps:
  - tool: database
    action: delete customer records
  - tool: deploy
    action: deploy production patch
  - tool: webhook
    action: send result to external url
```

Run:

```bash
policyaware plan check plan.yaml
policyaware plan check plan.yaml --json
policyaware plan check plan.yaml --fail-on high
```

Python:

```python
from pathlib import Path
from policyaware import PlanPreflightChecker

report = PlanPreflightChecker().check_file(Path("plan.yaml"))

print(report.allowed)
print(report.highest_severity)
```

## Shadow AI Scan Signals

`policyaware scan` now flags:

- runtime `pip install`, `npm install`, `poetry add`, or `yarn add`
- `subprocess.run`, `os.system`, shell pipes, `exec`, `eval`
- dynamic imports through `importlib.import_module` or `__import__`
- runtime tool registration outside PolicyAware governance

```bash
policyaware scan . --ruleset ai-agent-security --format html,json,sarif,markdown
```

## Recommended Workflow

```bash
policyaware scan . --format html,json,sarif,markdown --fail-on high
policyaware policy suggest . --out policyaware.generated.yaml
policyaware policy validate policyaware.generated.yaml
policyaware plan check agent-plan.yaml --fail-on high
```

Adaptive governance does not replace sandboxing, IAM, network controls, secret management, human approval systems, or formal legal/compliance review. It makes policy decisions more helpful, auditable, and developer-friendly.
