# PolicyAware Capabilities

PolicyAware is a policy-aware control plane for governed AI execution. The capabilities below are documented independently so users can adopt one feature at a time.

Each capability guide includes copy/paste code, YAML examples, and API tables that show the important classes, methods, result fields, and policy fields.

## Capability Map

| Category | Capability | Primary APIs |
| --- | --- | --- |
| Data protection | Detect and redact PII, PHI, secrets, and sensitive strings | `DataProtectionEngine`, `PresidioPIIClassifier` |
| Policy enforcement | Decide allow, deny, conditional allow, or approval required | `PolicyEngine`, `PolicySchemaValidator` |
| Gateway orchestration | Run request through data checks, risk, policy, routing, eval, audit | `Gateway`, `GatewayRequest` |
| Risk classification | Score requests as low, medium, high, or critical | `RiskClassifier` |
| Model routing | Select compliant model/provider by region, cost, risk, capability | `ModelRouter`, `ProviderRegistry` |
| Provider adapters | Call local or external model backends | `SimulatedProvider`, provider adapters |
| Tool governance | Govern MCP/agent connector and action permissions | `ToolPolicyEngine`, `ToolRegistry` |
| Evaluation | Check leakage, citations, policy consistency, golden datasets | `RuntimeEvaluator`, `EvalSuiteRunner` |
| Audit | Persist traces, replay requests, generate evidence bundles | `AuditLogger`, `SQLiteAuditLogger`, `AuditBundleWriter`, `TraceViewer` |
| Observability | Export local traces as Prometheus or OpenTelemetry-shaped data | `PrometheusExporter`, `OpenTelemetryJsonExporter` |
| Guardrails integrations | Orchestrate NeMo Guardrails, Guardrails AI, and custom validators inside the PolicyAware gateway flow | `GuardrailResult`, `NeMoGuardrailsAdapter`, `GuardrailsAIAdapter`, `Gateway.add_input_guard` |
| ML-assisted signals | Add optional PII, prompt-injection, domain/risk classifier signals | `CompositeMLClassifier`, `MLSignal`, ML adapters |
| Local code scan | Scan repos for PII, PHI, secrets, direct LLM calls, provider routing, MCP/tool use, RAG, guardrails usage, data residency, cost, policy YAML, config, and audit gaps | `LocalCodeScanner`, `ScanConfig`, `policyaware scan` |

## Capability Guides

- [Data Protection](Data-Protection)
- [Ready-To-Use YAML Policies](Ready-To-Use-YAML)
- [YAML Policy Templates](YAML-Policy-Templates)
- [Policy Enforcement](Policy-Enforcement)
- [Gateway Orchestration](Gateway-Orchestration)
- [Risk Classification](Risk-Classification)
- [Model Routing And Providers](Model-Routing-and-Providers)
- [Provider Adapter Examples](Provider-Adapter-Examples)
- [Tool Governance](Tool-Governance)
- [Evaluation](Evaluation)
- [Audit And Observability](Audit-and-Observability)
- [Guardrails Integrations](Guardrails-Integrations)
- [ML-Assisted Signals](ML-Assisted-Signals)
- [Local Code Scan](Local-Code-Scan)

## API Discovery Tables

| Guide | API Tables Included |
| --- | --- |
| [Data Protection](Data-Protection) | Main APIs, `DataFindings` result fields, policy fields |
| [Policy Enforcement](Policy-Enforcement) | Main APIs, `PolicyDecision` result fields, YAML policy context fields |
| [Gateway Orchestration](Gateway-Orchestration) | Main APIs, `GatewayRequest` fields, `GatewayResponse` fields |
| [Risk Classification](Risk-Classification) | Main APIs, `RiskAssessment` result fields, common risk inputs |
| [Model Routing And Providers](Model-Routing-and-Providers) | Main APIs, `ModelCandidate` fields, `RouteDecision` result fields, provider names |
| [Tool Governance](Tool-Governance) | Main APIs, `ToolCallRequest` fields, `ToolDecision` result fields |
| [Evaluation](Evaluation) | Main APIs, `EvalResult` fields, `EvalReport` fields, eval case YAML fields |
| [Audit And Observability](Audit-and-Observability) | Main APIs, `AuditTrace` fields, exporter APIs |
| [Guardrails Integrations](Guardrails-Integrations) | Adapter APIs, YAML guard config, metadata shape, scan checks |
| [ML-Assisted Signals](ML-Assisted-Signals) | Main APIs, `MLSignal` fields, YAML policy fields |
| [Local Code Scan](Local-Code-Scan) | Main APIs, `ScanFinding` fields, scan config YAML, suppressions, report formats |

## Recommended Learning Path

1. Start with `DataProtectionEngine` for simple string checks.
2. Add a YAML policy and test `PolicyEngine`.
3. Use `Gateway` for complete request handling.
4. Add `RiskClassifier`, `ModelRouter`, and audit storage.
5. Add tool governance for agents.
6. Run `policyaware scan .` to find governance and compliance gaps in local code.
7. Add optional ML signals only after the rules-based path is understood.
