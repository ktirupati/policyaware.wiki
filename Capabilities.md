# PolicyAware Capabilities

PolicyAware is an open-source AI gateway and agent control plane for governed LLM applications, RAG pipelines, MCP-style tools, and autonomous AI agents.

Unlike basic content filters that only check text strings, PolicyAware provides policy-aware governance across requests, tools, models, evaluations, audit traces, and local code scans. The capabilities below are documented independently so users can adopt one feature at a time.

Each capability guide includes copy/paste code, YAML examples, and API tables that show the important classes, methods, result fields, and policy fields.

For problem-oriented guides, see [Use Cases](Use-Cases), including AI firewall for LLM agents, MCP tool permission gateway, policy-as-code for LLMs, centralized policy distribution, PII redaction, token budgets, and OpenTelemetry audit logging.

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
| Blocked-action handshakes | Preserve structured denial and approval payloads for API routers, logs, and traces | `PolicyAwareRejection`, `policy_rejection`, `tool_rejection` |
| ML-assisted signals | Add optional PII, prompt-injection, domain/risk classifier signals | `CompositeMLClassifier`, `MLSignal`, ML adapters |
| Local code scan | Scan repositories for AI governance, compliance, PII, PHI, secrets, model calls, tool use, RAG, data residency, and audit gaps | `LocalCodeScanner`, `ScanConfig`, `policyaware scan` |
| Guardrails integrations | Orchestrate NeMo Guardrails, Guardrails AI, or custom validators as optional input/output guards | `NeMoGuardrailsAdapter`, `GuardrailsAIAdapter`, `GuardrailResult` |
| Framework callbacks | Add lightweight LangChain and LlamaIndex callbacks for streamed-token aggregation, policy review, and output leakage checks | `PolicyAwareCallbackHandler`, `PolicyAwareCallbackResult` |
| LangGraph integration | Add dependency-free node/state governance and tool-call checks to graph-based agents | `PolicyAwareNodeGuard`, `PolicyAwareNodeResult` |
| Haystack integration | Add Haystack-style RAG query, output, and agent tool governance components | `PolicyAwareInputComponent`, `PolicyAwareOutputComponent`, `PolicyAwareToolGovernanceComponent` |
| Microsoft AGT-style interop | Export PolicyAware policy, tool, gateway, and audit decisions as dependency-free agent-governance evidence JSON | `to_agt_decision`, `to_agt_tool_evidence`, `to_agt_gateway_evidence`, `to_agt_audit_evidence` |
| Integration recommender | Recommend the best PolicyAware integration from project signals and user needs | `IntegrationRecommender`, `policyaware integrations recommend` |
| CLI usability | Diagnose installs, run examples, create recommendation reports, and migrate policy files | `policyaware doctor`, `policyaware examples`, `policyaware policy migrate` |
| Policy packs | Copy compliance-oriented starter policies for common governance profiles | `policyaware policy packs`, `copy_policy_pack` |
| Policy composition | Compose global, compliance, region, tenant, app, and local policy layers with deny-wins override semantics | `PolicyComposer`, `policyaware policy compose` |
| HTTP sidecar | Let non-Python services call PolicyAware over local HTTP | `policyaware up`, `PolicyAwareSidecar` |
| Sidecar auth and security boundaries | Run PolicyAware as an authenticated out-of-process control point | `policyaware up --require-auth` |
| Dynamic policy distribution | Load central policies from file, HTTP(S), AWS S3, Google Cloud Storage, or ADLS Gen2, refresh on a TTL, cache last known-good policy, and fail closed | `Gateway.from_policy_source`, `policyaware policy pull` |
| Dynamic policy retry protection | Prevent central policy retry storms with fetch timeouts, exponential backoff, and jitter | `DynamicPolicyEngine`, `policyaware up --policy-timeout-seconds` |
| Stateful session governance | Track cumulative sensitive data and repeated tool calls across a conversation or agent run | `SessionStateMonitor`, `policyaware up --session-state` |
| Enterprise hardening | Add SQLite state, emergency revoke lists, checksum pinning, and signed audit traces | `SQLiteSessionStateStore`, `EmergencyRevokeList`, `IntegritySigner` |
| Policy rollout and trace correlation | Shadow/canary candidate policies, parent trace IDs, session IDs, and governance dashboards | `PolicyRollout`, `GovernanceDashboard` |
| Observability templates | Connect PolicyAware outputs to Grafana, Prometheus, OTel, SIEM, and GRC workflows | `examples/observability` |
| Policy contract checks | Prevent drift between YAML tool policy and Python tool signatures | `PolicyContractChecker`, `policyaware contract check` |
| Adaptive governance | Generate policies from scan findings, synthesize sensitive values, safely rewrite risky trajectories, preflight agent plans, and detect shadow AI patterns | `PolicySuggester`, `PlanPreflightChecker`, `DataProtectionEngine.synthesize`, `safe_rewrite` |

## Capability Guides

- [Data Protection](Data-Protection)
- [Ready-To-Use YAML Policies](Ready-To-Use-YAML)
- [YAML Policy Templates](YAML-Policy-Templates)
- [Policy Enforcement](Policy-Enforcement)
- [Gateway Orchestration](Gateway-Orchestration)
- [Risk Classification](Risk-Classification)
- [Model Routing And Providers](Model-Routing-and-Providers)
- [Provider Adapter Examples](Provider-Adapter-Examples)
- [Usage Modes](Usage-Modes)
- [Enterprise Readiness](Enterprise-Readiness)
- [Limitations And Scope](Limitations-And-Scope)
- [Security Model](Security-Model)
- [Security Boundaries](Security-Boundaries)
- [Examples Matrix](Examples-Matrix)
- [Compatibility And Integration Status](Compatibility)
- [Tool Governance](Tool-Governance)
- [MCP Policy Proxy](MCP-Policy-Proxy)
- [Evaluation](Evaluation)
- [Audit And Observability](Audit-and-Observability)
- [ML-Assisted Signals](ML-Assisted-Signals)
- [Local Code Scan](Local-Code-Scan)
- [Guardrails Integrations](Guardrails-Integrations)
- [LangChain And LlamaIndex Callback Integrations](Framework-Callbacks)
- [LangGraph Integration](LangGraph-Integration)
- [Haystack Integration](Haystack-Integration)
- [Microsoft AGT-Style Interop](Microsoft-AGT-Interop)
- [Integration Recommender](Integration-Recommender)
- [CLI Usability Commands](CLI-Usability)
- [Policy Packs](Policy-Packs)
- [Policy Composition](Policy-Composition)
- [HTTP Sidecar Gateway](HTTP-Sidecar-Gateway)
- [Dynamic Policy Distribution](Dynamic-Policy-Distribution)
- [Stateful Session Governance](Stateful-Session-Governance)
- [Enterprise Hardening](Enterprise-Hardening)
- [Policy Rollout And Trace Correlation](Policy-Rollout-And-Trace-Correlation)
- [Observability Templates](Observability-Templates)
- [Policy Contract Checks](Policy-Contract-Checks)
- [Adaptive Governance](Adaptive-Governance)
- [Enterprise Structural Layers](Enterprise-Structural-Layers)
- [Edge And Policy Intelligence](Edge-And-Policy-Intelligence)
- [Integration Strategy](Integration-Strategy)
- [Lightweight Benchmarks](Benchmarks)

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
| [Audit And Observability](Audit-and-Observability) | Main APIs, `AuditTrace` fields, exporter APIs, blocked-action telemetry attributes |
| [ML-Assisted Signals](ML-Assisted-Signals) | Main APIs, `MLSignal` fields, YAML policy fields |
| [Local Code Scan](Local-Code-Scan) | Main APIs, `ScanFinding` fields, scan config YAML, CLI output formats |
| [Guardrails Integrations](Guardrails-Integrations) | Main APIs, `GuardrailResult` fields, optional extras, adapter examples |
| [LangChain And LlamaIndex Callback Integrations](Framework-Callbacks) | Main APIs, callback event methods, `PolicyAwareCallbackResult` fields, YAML example |
| [LangGraph Integration](LangGraph-Integration) | Main APIs, node/state guard examples, tool-call governance YAML |
| [Haystack Integration](Haystack-Integration) | Main APIs, RAG query guard, output evaluator, tool governance component, YAML example |
| [Microsoft AGT-Style Interop](Microsoft-AGT-Interop) | Main APIs, evidence JSON fields, tool-governance YAML, agent evidence export example |
| [Integration Recommender](Integration-Recommender) | Main APIs, CLI examples, detected project signals, recommendation output schema |
| [CLI Usability Commands](CLI-Usability) | Doctor checks, example runner, HTML recommendation report, conservative policy migration |
| [Policy Packs](Policy-Packs) | Pack list/copy/show commands, included starter policies, Python API |
| [Policy Composition](Policy-Composition) | Hierarchical policy layers, deny-wins precedence, broadening exceptions, CLI and Python examples |
| [HTTP Sidecar Gateway](HTTP-Sidecar-Gateway) | Endpoints, curl examples, non-Python service pattern, structured rejection payloads |
| [Security Boundaries](Security-Boundaries) | Embedded SDK vs authenticated sidecar/gateway deployment guidance |
| [Dynamic Policy Distribution](Dynamic-Policy-Distribution) | Central file, HTTP(S), S3, GCS, or ADLS Gen2 policy source, refresh interval, cache, and emergency revoke pattern |
| [Stateful Session Governance](Stateful-Session-Governance) | Cumulative leakage and repeated tool-call detection across a session |
| [Enterprise Hardening](Enterprise-Hardening) | SQLite state, emergency revokes, checksum pinning, signed audit traces |
| [Policy Rollout And Trace Correlation](Policy-Rollout-And-Trace-Correlation) | Shadow/canary rollout, parent trace/session IDs, dashboard |
| [Observability Templates](Observability-Templates) | Grafana, Prometheus, OpenTelemetry, SIEM/GRC export pattern |
| [Policy Contract Checks](Policy-Contract-Checks) | Contract drift checks, naming conventions, CI gate examples |
| [Adaptive Governance](Adaptive-Governance) | Policy suggestion, synthetic redaction, safe rewrite, plan preflight, and shadow AI scan examples |

## Recommended Learning Path

1. Start with `DataProtectionEngine` for simple string checks.
2. Add a YAML policy and test `PolicyEngine`.
3. Use `Gateway` for complete request handling.
4. Add `RiskClassifier`, `ModelRouter`, and audit storage.
5. Add tool governance for agents.
6. Run `policyaware scan .` to find governance and compliance gaps in local code.
7. Use policy packs and policy composition when multiple teams own different policy layers.
8. Add dynamic policy distribution when many services need central policy updates.
9. Add optional ML signals only after the rules-based path is understood.

## Feedback And User Stories

PolicyAware improves through real-world user feedback.

- Private structured feedback form: https://docs.google.com/forms/d/e/1FAIpQLSc2QcQydjXZ0YF9bbVSpudoM5y8noxIP5jU-acVmjlyvf6Slg/viewform
- Public GitHub Discussions: https://github.com/ktirupati/policyaware/discussions
- Testimonials and Show and Tell: https://github.com/ktirupati/policyaware/discussions/categories/show-and-tell

Please do not share secrets, private prompts, PHI, PII, customer data, or confidential internal details.
