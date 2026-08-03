# Integration Strategy

PolicyAware is a vendor-neutral AI gateway and agent control plane. It integrates with popular frameworks without making them mandatory dependencies.

## Base Install

```bash
pip install policyaware
```

Optional extras:

```bash
pip install "policyaware[privacy]"
pip install "policyaware[guardrails]"
pip install "policyaware[haystack]"
pip install "policyaware[providers]"
pip install "policyaware[ml]"
pip install "policyaware[all]"
```

## Official Vs Compatible

Unless explicitly stated, external project names do not imply affiliation, endorsement, or official support from those projects.

| Term | Meaning |
| --- | --- |
| Available | Implemented and tested inside PolicyAware. |
| Optional adapter | Requires an optional third-party package. |
| Compatible | Designed to work with a framework pattern, but not an official partnership. |
| AGT-style | Dependency-free evidence shape, not an official Microsoft wire contract. |

## Discovery

```bash
policyaware integrations list
policyaware integrations list --json
```
