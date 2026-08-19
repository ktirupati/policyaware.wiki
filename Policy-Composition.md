# Policy Composition And Hierarchical Overrides

PolicyAware supports hierarchical policy composition for enterprise AI teams that
need predictable governance across many applications, tenants, regions, and
agent workflows.

The feature lets different teams own separate policy files and compile them into
one deterministic runtime policy.

## Why This Exists

Enterprise AI policy is rarely owned by one team:

- security owns global deny rules
- compliance owns healthcare, finance, legal, HR, or EU AI Act rules
- regional teams own data residency rules
- tenant teams own customer-specific restrictions
- application teams own service-specific rules
- local teams may need time-bound experiments

Policy composition prevents every service from copying and editing one huge YAML
file.

## Precedence Model

PolicyAware composes layers in this order:

```text
emergency > global > compliance > region > tenant > app > local_override
```

The composed policy still uses normal PolicyAware deny-first behavior:

```text
deny -> require_approval -> allow/transform -> default
```

That means a local allow cannot bypass a higher-precedence explicit deny.

## Safety Rules

| Rule | Behavior |
| --- | --- |
| Emergency policies win first | Use emergency layers for immediate fleet-wide revokes. |
| Explicit deny wins | A lower-precedence allow cannot bypass a higher-precedence deny. |
| Local policies may restrict more | App/local layers can add stricter denies, approvals, and narrower allows. |
| Broadening must be explicit | Local broadening requires `allow_broadening: true`, `ticket`, and `expires_at`. |
| Rules are namespaced | Example: `global.corporate.deny_phi_external`. |
| Output is standard YAML | Load the composed file with `Gateway.from_policy_file(...)`. |

## Copy-Paste YAML

`global-corporate.yaml`:

```yaml
id: global_corporate_policy
default: deny

rules:
  - name: deny_secret_leakage
    effect: deny
    when:
      data.contains_secrets: true

  - name: deny_phi_to_external_models
    effect: deny
    when:
      data.contains_phi: true
      request.model_scope: external

  - name: require_approval_for_high_risk
    effect: require_approval
    when:
      risk.tier_in:
        - high
        - critical
```

`claims-assistant.yaml`:

```yaml
id: claims_assistant_app_policy
default: deny

rules:
  - name: allow_support_summaries
    effect: allow
    when:
      user.role_in:
        - support_agent
        - claims_adjuster
      request.task_type: summarization
      risk.tier_in:
        - low
        - medium

  - name: redact_pii_for_support
    effect: transform
    action: redact
    when:
      data.contains_pii: true
      user.role: support_agent
```

`local-safe-experiment.yaml`:

```yaml
id: local_safe_experiment_policy
default: deny

rules:
  - name: allow_internal_low_risk_research
    effect: allow
    when:
      request.model_scope: internal
      user.role: researcher
      risk.tier: low
```

`policy-stack.yaml`:

```yaml
layers:
  - name: corporate
    level: global
    path: global-corporate.yaml

  - name: claims_app
    level: app
    path: claims-assistant.yaml

  - name: safe_local_experiment
    level: local_override
    path: local-safe-experiment.yaml
```

## CLI

Check the hierarchy:

```bash
policyaware policy compose-check policy-stack.yaml
```

Compile the final runtime policy:

```bash
policyaware policy compose policy-stack.yaml --out policyaware.composed.yaml
policyaware policy validate policyaware.composed.yaml
```

Use the composed policy:

```python
from policyaware import Gateway

gateway = Gateway.from_policy_file("policyaware.composed.yaml")
```

## Unsafe Override Example

This local policy attempts to allow external model use for PHI:

```yaml
id: unsafe_local_experiment
default: deny

rules:
  - name: allow_external_phi_experiment
    effect: allow
    when:
      data.contains_phi: true
      request.model_scope: external
      user.role: researcher
```

If the global layer denies PHI to external models, PolicyAware blocks this local
override with:

```text
POLICY_COMPOSITION.DENY_OVERRIDE_BLOCKED
```

This is expected. The higher-precedence deny wins.

## Time-Bound Exceptions

Use broadening only for approved temporary exceptions:

```yaml
layers:
  - name: corporate
    level: global
    path: global-corporate.yaml

  - name: local_phi_experiment
    level: local_override
    path: local-experiment.yaml
    allow_broadening: true
    ticket: SEC-1234
    expires_at: "2026-09-01"
```

PolicyAware records the exception as:

```text
POLICY_COMPOSITION.BROADENING_EXCEPTION
```

If the ticket or expiry is missing, strict composition fails with:

```text
POLICY_COMPOSITION.EXCEPTION_METADATA_REQUIRED
```

## Python API

```python
from pathlib import Path
import yaml

from policyaware import PolicyComposer
from policyaware.policy_composition import load_policy_layers

layers = load_policy_layers("policy-stack.yaml")
report = PolicyComposer(strict=True).compose(layers)

for finding in report.findings:
    print(finding.severity, finding.code, finding.message)

if report.has_errors:
    raise SystemExit("Policy composition failed")

Path("policyaware.composed.yaml").write_text(
    yaml.safe_dump(report.composed_policy, sort_keys=False),
    encoding="utf-8",
)
```

## CI/CD

Use the official GitHub Action for pull-request scanning:

```yaml
- uses: actions/checkout@v4
- uses: ktirupati/policyaware-action@v1
```

For deeper policy CI/CD:

```bash
policyaware policy validate policyaware.yaml
policyaware policy compose-check policy-stack.yaml
policyaware policy compose policy-stack.yaml --out policyaware.composed.yaml
policyaware policy validate policyaware.composed.yaml
policyaware contract check ./src --policy tool-governance.yaml --fail-on high
policyaware scan ./src --format html,json,sarif,markdown --fail-on high
```

## Recommended Enterprise Pattern

```text
central policy source
  emergency-revoke.yaml
  global-corporate.yaml
  compliance/healthcare.yaml
  region/us.yaml
  tenant/acme.yaml

service repository
  app-policy.yaml
  local-experiment.yaml
  policy-stack.yaml
  policyaware.composed.yaml
```

Run `compose-check` in CI, compile the final policy before deployment, validate
the composed policy, and require ticket plus expiry for any local broadening.
