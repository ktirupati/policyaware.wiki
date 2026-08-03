# CLI Usability

PolicyAware includes commands to diagnose setup, discover examples, run examples, migrate policies, and generate integration recommendation reports.

## Doctor

```bash
policyaware doctor
policyaware doctor --json
policyaware doctor --policy policyaware.yaml
```

Checks Python version, base dependencies, optional extras, provider environment variable presence, and optional policy validity. Provider checks never print secret values.

## Examples

```bash
policyaware examples list
policyaware examples list --json
policyaware examples run langgraph-agent-governance
policyaware examples run enterprise-ai-control-plane
```

The runner only executes known bundled examples from a local repository checkout.

## Integration HTML Report

```bash
policyaware integrations recommend . --html integration-report.html
policyaware integrations recommend . --use-case rag --framework haystack --needs "citations pii audit" --html integration-report.html
```

## Policy Migration

```bash
policyaware policy migrate policyaware.yaml --to 0.3 --out policyaware.v0.3.yaml
policyaware policy validate policyaware.v0.3.yaml
```

The migration helper is conservative and does not rewrite rule semantics.
