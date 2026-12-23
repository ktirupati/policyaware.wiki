# Policy Change Impact Replay

`policyaware policy replay` compares an approved baseline and a candidate policy using deterministic JSON fixtures. It helps catch policy regressions before rollout by showing cases whose decisions, actions, or matched rules change.

## Run The Bundled Example

From the PolicyAware repository root:

```bash
policyaware policy replay \
  examples/policy-impact-replay/baseline.yaml \
  examples/policy-impact-replay/candidate.yaml \
  --cases examples/policy-impact-replay/cases.json \
  --html policy-impact-report.html
```

The example has an analyst case that is denied by the baseline and allowed by the candidate. In CI, fail on newly allowed cases and candidate rules that no case exercises:

```bash
policyaware policy replay baseline.yaml candidate.yaml \
  --cases tests/policy-cases.json \
  --fail-on-newly-allowed \
  --fail-on-uncovered-rules \
  --json
```

## Fixture Format

```json
{
  "cases": [
    {
      "id": "support-standard-request",
      "request": {
        "tenant": "demo",
        "app": "support-api",
        "user": {"role": "support"},
        "context": {"risk": "low"}
      },
      "prompt": "Review synthetic ticket TEST-100 for alex@example.com."
    }
  ]
}
```

Use synthetic or otherwise approved test data. The prompt is inspected locally by PolicyAware's deterministic data-protection checks; replay does not call a model. JSON and HTML reports omit the prompt and fixture values, but include case IDs, decisions, actions, matched rules, reasons, and policy fingerprints. Do not put sensitive values in case IDs or policy rule names.

## Coverage And Limits

Rule coverage reports whether each candidate rule was returned as matched by at least one fixture. `--fail-on-uncovered-rules` can gate CI on rules with no fixture reach. It is not condition/branch coverage, does not check that each fixture has a predeclared expected result, and does not establish that the policy is correct or secure. Add positive and negative cases for each rule.

Replay is deterministic for fixed policies, fixtures, and PolicyAware version. It covers only request fields included in the fixture set; omitted production context can change runtime behavior. Pair replay with schema validation and structural policy diff:

```bash
policyaware policy validate candidate.yaml --strict
policyaware policy diff baseline.yaml candidate.yaml --fail-on-relaxed
policyaware policy replay baseline.yaml candidate.yaml --cases tests/policy-cases.json --fail-on-newly-allowed
```

For the complete guide and Python API, see the repository's [policy impact replay guide](https://github.com/ktirupati/policyaware/blob/main/docs/policy-impact-replay.md).
