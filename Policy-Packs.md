# Policy Packs

PolicyAware includes bundled starter policy packs so teams do not have to begin with blank YAML.

These are policy-as-code starting points, not legal certifications or complete regulatory control mappings. They encode example runtime controls; they do not determine whether a system or organization is subject to a regulation or compliant with it. Review and adapt them with security, privacy, compliance, and legal stakeholders before production use.

## CLI

```bash
policyaware policy packs list
policyaware policy packs show healthcare-hipaa
policyaware policy packs copy healthcare-hipaa --out policyaware.yaml
policyaware policy validate policyaware.yaml
```

## Included Packs

| Pack | Use When |
| --- | --- |
| `healthcare-hipaa` | Healthcare workflows need PHI/PII handling, US-region controls, and high-risk approval. |
| `finance` | Financial workflows need PII redaction and money-movement approval. |
| `eu-ai-act-high-risk` | EU high-risk AI workflows need personal-data redaction and human oversight. |
| `soc2-ai-controls` | Internal AI systems need controls around secrets, PII, production changes, approvals, and evidence. |

## Python

```python
from policyaware import copy_policy_pack, list_policy_packs

for pack in list_policy_packs():
    print(pack.id)

copy_policy_pack("healthcare-hipaa", "policyaware.yaml")
```
