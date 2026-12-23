# CLI Reference

The `policyaware` CLI helps developers test policies, explain decisions, classify risk, validate tool governance, run evals, and inspect audit data.

## Version

```bash
policyaware --version
```

## Policy Commands

Run a zero-config policy doctor demo:

```bash
policyaware quickstart
policyaware quickstart --json
policyaware quickstart --no-write
policyaware demo doctor
policyaware demo doctor --json
```

Generate a NIST-aligned starter policy:

```bash
policyaware init
policyaware init --profile mcp --out mcp-policy.yaml
policyaware init --profile rag --out rag-policy.yaml
policyaware init --profile pii --out pii-policy.yaml
policyaware init --profile agent --out agent-policy.yaml
policyaware init --out config/policyaware.yaml
policyaware init --out policyaware.yaml --force
```

Validate a YAML policy:

```bash
policyaware policy validate examples/policies/basic.yaml
policyaware policy validate examples/policies/basic.yaml --json
policyaware policy validate examples/policies/basic.yaml --strict
policyaware policy validate examples/policies/basic.yaml --strict --format github
```

Summarize policy coverage and effect counts:

```bash
policyaware policy summarize policyaware.yaml
policyaware policy summarize policyaware.yaml --json
```

Print validated policy provenance for a release record or CI artifact:

```bash
policyaware policy fingerprint policyaware.yaml
policyaware policy fingerprint policyaware.yaml --json
policyaware policy fingerprint policyaware.yaml --expected-sha256 <approved-sha256> --json
```

The command validates the policy and reports its ID, optional revision, schema version, and canonical SHA-256. Formatting-only YAML changes do not change the fingerprint. `--expected-sha256` adds a CI check: JSON includes `matches_expected`, and a mismatch exits nonzero. A fingerprint identifies content but is not a signature or approval attestation.

Store the approved provenance in a reviewable lockfile:

```bash
policyaware policy lock create policyaware.yaml --out policyaware.lock.json
policyaware policy lock verify policyaware.yaml --lock-file policyaware.lock.json --json
```

After an approved policy edit, explicitly refresh the existing lock and review both hashes:

```bash
policyaware policy lock update policyaware.yaml \
  --lock-file policyaware.lock.json \
  --force \
  --json
```

`--force` is required. The command validates the lock and policy, then atomically refreshes the lock. JSON includes `previous_sha256`, `updated_sha256`, and `changed`.

Creation refuses to overwrite a lock unless `--force` is supplied. Verification validates the policy and exits nonzero on hash drift. The JSON lockfile is not signed; review and protect it like other policy source files.

Lint risky policy design beyond schema validation:

```bash
policyaware policy lint policyaware.yaml
policyaware policy lint policyaware.yaml --fail-on high
```

Run a one-command validation, lint, summary, and readiness rollup:

```bash
policyaware policy doctor policyaware.yaml
policyaware policy doctor policyaware.yaml --json
policyaware policy doctor policyaware.yaml --fail-on high
```

Run a lightweight production-readiness checklist:

```bash
policyaware policy checklist policyaware.yaml
policyaware policy checklist policyaware.yaml --json
policyaware policy checklist policyaware.yaml --fail-on high
```

Normalize YAML for clean policy-as-code diffs:

```bash
policyaware policy normalize policyaware.yaml --out policyaware.normalized.yaml
policyaware policy normalize policyaware.yaml --in-place
```

Compare policy changes before review:

```bash
policyaware policy diff old-policy.yaml new-policy.yaml
policyaware policy diff old-policy.yaml new-policy.yaml --fail-on-relaxed
```

Replay sanitized deterministic fixtures against baseline and candidate policies. The report shows changed outcomes and candidate rule fixture coverage:

```bash
policyaware policy replay \
  examples/policy-impact-replay/baseline.yaml \
  examples/policy-impact-replay/candidate.yaml \
  --cases examples/policy-impact-replay/cases.json \
  --html policy-impact-report.html

policyaware policy replay baseline.yaml candidate.yaml \
  --cases tests/policy-cases.json \
  --fail-on-newly-allowed \
  --fail-on-uncovered-rules \
  --json
```

The fixture replay does not call a model and omits prompts/fixture values from reports. Rule coverage means a rule was reported as matched at least once; it is not condition coverage or a proof of policy correctness. See [Policy Change Impact Replay](Policy-Impact-Replay).

Check a hierarchical policy stack:

```bash
policyaware policy compose-check examples/policy-composition/policy-stack-safe.yaml
```

Compile global, compliance, tenant, app, and local policy layers into one runtime policy:

```bash
policyaware policy compose examples/policy-composition/policy-stack-safe.yaml \
  --out policyaware.composed.yaml

policyaware policy validate policyaware.composed.yaml
```

Run a basic policy test:

```bash
policyaware policy test examples/policies/basic.yaml
```

Explain a policy decision:

```bash
policyaware policy explain examples/policies/basic.yaml \
  --prompt "Email jane@example.com about the claim"
```

## Risk Classification

```bash
policyaware risk classify "Summarize this patient diagnosis" --domain healthcare
```

## Data Protection Helpers

Inspect sensitive-data categories without redacting the text:

```bash
policyaware protect inspect "Email jane@example.com or call 212-555-7890"
policyaware protect inspect "Email jane@example.com" --json
```

Preview deterministic redaction:

```bash
policyaware protect redact "Email jane@example.com or call 212-555-7890"
policyaware protect redact "Email jane@example.com" --json
```

Generate synthetic replacements that preserve useful formats:

```bash
policyaware protect synthesize "Email jane@example.com or call 212-555-7890"
```

## Tool Governance

```bash
policyaware tools check examples/policies/tool-governance.yaml \
  --agent code_assistant \
  --connector github \
  --action create_pr \
  --role developer
```

## Evaluation

```bash
policyaware eval run examples/evals/executable_governance_cases.yaml \
  --policy-file examples/policies/basic.yaml
```

## Guardrails

List NeMo Guardrails, Guardrails AI, or custom guards declared in a policy:

```bash
policyaware guards list examples/full-stack-guardrails/policy.yaml
```

Use this before rollout to confirm which input and output guard adapters will run for a policy.

## Audit

Create an audit bundle:

```bash
policyaware audit bundle .policyaware/traces.jsonl --output audit_bundle
```

Replay a trace:

```bash
policyaware audit replay .policyaware/traces.jsonl --trace-id trc_example
```

Create an HTML trace viewer:

```bash
policyaware audit view .policyaware/traces.jsonl --output trace-viewer.html
```

## Local Code Scan

Generate the default HTML report:

```bash
policyaware scan . --out policyaware-scan-report.html
```

Generate HTML, JSON, SARIF, and Markdown reports:

```bash
policyaware scan . --format html,json,sarif,markdown
```

Use a scan config YAML:

```bash
policyaware scan . --config examples/policyaware-scan.yaml
```

### Use a built-in ruleset

```bash
policyaware scan . --ruleset ai-agent-security
```

Available rulesets are `all`, `ai-agent-security`, `prompt-injection`,
`secrets`, `mcp-security`, and `enterprise-governance`. A custom `--config`
cannot be combined with a non-default ruleset.

Fail CI on high or critical findings:

```bash
policyaware scan . --fail-on high
```

Scan only changed files:

```bash
policyaware scan . --diff --diff-base origin/main
```

Use a baseline of accepted findings:

```bash
policyaware scan . --write-baseline policyaware-baseline.json
policyaware scan . --baseline policyaware-baseline.json --fail-on high
```

Write specific report paths:

```bash
policyaware scan . \
  --out policyaware-scan-report.html \
  --json policyaware-scan-report.json \
  --sarif policyaware-scan-report.sarif \
  --markdown policyaware-scan-report.md
```

Control scope:

```bash
policyaware scan . --include ".py,.yaml,.json,.ipynb,.tf"
policyaware scan . --exclude "tests,fixtures,generated"
policyaware scan . --ignore-file .policyawareignore
policyaware scan . --max-file-size 1mb
```

## Observability

Prometheus text output:

```bash
policyaware observability prometheus .policyaware/traces.jsonl
```

OpenTelemetry-shaped JSON:

```bash
policyaware observability otel-json .policyaware/traces.jsonl
```

## Local Simulation

```bash
policyaware dev simulate examples/policies/basic.yaml
```
