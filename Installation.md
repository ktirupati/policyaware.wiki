# Installation

## Install From PyPI

```bash
pip install policyaware
```

Verify the CLI:

```bash
policyaware --help
```

Upgrade:

```bash
pip install --upgrade policyaware
```

## Optional Provider Dependencies

Install provider extras when using cloud provider adapters that need extra SDKs:

```bash
pip install "policyaware[providers]"
```

## Local Development

Clone the repository:

```bash
git clone https://github.com/ktirupati/policyaware.git
cd policyaware
pip install -e ".[dev]"
```

Run checks:

```bash
pytest
ruff check src tests examples scripts
python -m build
twine check dist/*
```

## First CLI Checks

```bash
policyaware policy validate examples/policies/basic.yaml
policyaware policy test examples/policies/basic.yaml
policyaware policy explain examples/policies/basic.yaml --prompt "Email jane@example.com"
policyaware risk classify "Summarize this patient diagnosis" --domain healthcare
```
