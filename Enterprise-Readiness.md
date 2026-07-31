# Enterprise Readiness

PolicyAware is designed for enterprise AI teams that need governance controls across LLM apps, RAG pipelines, MCP-style tool use, autonomous agents, and local code review.

## Readiness Checklist

| Area | PolicyAware Support |
| --- | --- |
| Policy-as-code | YAML policies with schema validation, deny-by-default behavior, transforms, approval outcomes, and reason codes. |
| Data protection | PII, PHI, secrets, sensitive data detection, redaction actions, and optional Presidio-based privacy detection. |
| Risk classification | Deterministic risk tiering based on sensitivity, role, domain, tools, autonomy, action type, and business impact. |
| Agent/tool governance | MCP-style connector/action checks, role controls, approval flags, and audit-ready decisions. |
| Model governance | Vendor-neutral routing abstractions and provider adapters for local and external model platforms. |
| Guardrail orchestration | Optional adapters for NeMo Guardrails, Guardrails AI, and custom validators. |
| Runtime evaluation | Leakage checks, citation checks, policy consistency scoring, and golden dataset support. |
| Auditability | JSONL and SQLite audit storage, replay-ready traces, trace viewer, and audit bundle generation. |
| Observability | Prometheus-style and OpenTelemetry-shaped exports for monitoring workflows. |
| Local code governance | `policyaware scan` with HTML, JSON, SARIF, and Markdown outputs. |

## Recommended Controls

- Keep `default: deny` in production policies.
- Store policies in source control and review them like application code.
- Use `policyaware scan` in CI before release.
- Export SARIF scan results to GitHub code scanning or compatible security tools.
- Require approval for high-risk, regulated, destructive, or autonomous tool actions.
- Live-test provider adapters in your own environment because cloud credentials, endpoints, and quotas are enterprise-specific.

## Evidence Artifacts

PolicyAware can generate or support policy decision reports, audit traces, trace viewer HTML, audit bundles, scan HTML reports, SARIF reports, eval reports, YAML policy templates, and reason-code explanations.
