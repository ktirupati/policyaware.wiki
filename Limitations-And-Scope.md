# Limitations And Scope

PolicyAware is designed to be practical, modular, and enterprise-friendly. This page explains what the framework currently does well and what users must still configure or validate in their own environment.

## Current Limitations

| Area | Current Scope |
| --- | --- |
| Deployment model | PolicyAware is an adoption-ready open-source framework that teams embed and operate in their own AI applications, platforms, and CI workflows. It is not a hosted SaaS product; teams bring their preferred identity, storage, dashboard, and workflow systems. |
| Real provider calls | Provider adapters are implemented structurally, but live calls require user-supplied credentials, endpoints, model names, regions, quotas, and cloud permissions. |
| Callback enforcement | LangChain/LlamaIndex callbacks observe prompts and outputs, aggregate streamed tokens, and report governance results. They do not replace full execution control from `Gateway.chat(...)`. |
| Static scanning | `policyaware scan` finds likely risks through static analysis. It does not prove runtime exploitability or replace secure code review. |
| ML classifiers | The base package uses local rules and patterns. Deeper ML detection, such as Presidio privacy detection or ProtectAI/Transformers classifiers, is optional and license/dependency dependent. |
| Guardrail libraries | NeMo Guardrails and Guardrails AI are optional adapters. Their behavior depends on user-provided guardrail configurations. |
| Latency overhead | PolicyAware adds governance work before and after model calls. The base path is local and lightweight, but optional ML and external guardrail engines can add more overhead. |
| Compliance | PolicyAware produces governance evidence, but it is not a legal certification tool by itself. Compliance teams must review policies, audit retention, controls, and deployment procedures. |

## Deployment Scope

PolicyAware should be evaluated as a production-oriented governance control plane that can be embedded into enterprise AI systems.

It provides native policy enforcement, local scanning, data protection patterns, tool governance, audit traces, routing abstractions, eval hooks, docs, and CLI workflows. Enterprise teams can connect their preferred SSO, approval workflow, SIEM, GRC, dashboard, or long-term storage systems around these controls.

It also intentionally orchestrates specialized tools instead of replacing all of them. Microsoft Presidio can provide stronger PII detection, ProtectAI/Transformers can provide prompt-injection or domain-risk signals, and NeMo Guardrails or Guardrails AI can provide deeper guardrail behavior. Without these optional extras, native coverage is lighter but faster and easier to install.

## Recommended Production Validation

1. Validate policy YAML against real roles, tenants, regions, and business workflows.
2. Test provider adapters with actual credentials, endpoints, quotas, and model names.
3. Run golden dataset evaluations for expected allow, deny, redact, and approval paths.
4. Tune scan exclusions, severity thresholds, and baseline files for your repository.
5. Configure audit storage and retention according to enterprise requirements.
6. Review optional ML and guardrail dependency licenses.
7. Add approval integrations for high-risk or regulated workflows.
8. Use callbacks for observation and `Gateway.chat(...)` where central execution control is required.
9. Benchmark request-time overhead in your own application path.
