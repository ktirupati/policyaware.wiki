# Capabilities, Boundaries, And Deployment Choices

PolicyAware is an application-level AI governance framework. This page summarizes its current scope and where teams should pair it with other systems.

## Current Scope At A Glance

| Area | PolicyAware provides | It does not provide |
| --- | --- | --- |
| Runtime governance | Deterministic policy decisions for requests, context, routing, budgets, and tool actions, with optional data-protection and guardrail integrations. | A universal semantic judge for every implied policy violation. |
| Validator ecosystem | Built-in policy/rule checks and adapter points for configured external or custom validators. | A first-party, centrally curated catalog comparable to a large community validator hub. External validator maturity, dependencies, behavior, and licenses vary. |
| Stateful sessions | Threshold-based tracking of cumulative sensitive findings and repeated tool actions when the application supplies stable session identity and configures state storage. | Automatic semantic detection of gradual conversational drift or a general-purpose dialogue-flow engine. |
| Audit and compliance evidence | Decisions from configured policy engines can include policy ID/version/schema version and SHA-256 configuration fingerprint; audit bundles, scan findings, and telemetry can support downstream review. Audit snapshots can omit free-text payloads in metadata mode. | Automatic, legally validated mapping of every event to NIST AI RMF, ISO/IEC 42001, or EU AI Act controls; a formal compliance assessment or certification. |
| Deployment | Python SDK/CLI and an HTTP sidecar API for explicitly submitted governance checks. | A mature, transparent, OpenAI-compatible reverse proxy or turnkey high-throughput, multi-tenant, multi-region gateway with fleet-wide push updates and connection-pool management. |
| Execution security | Policy checks before governed tool actions, plus structured deny and approval-required results. | OS-level sandboxing, secure-memory isolation, guaranteed RAM wiping, or protection after application-process compromise. |

## Deployment Choices

- **SDK:** Direct Python integration. Every relevant model/tool path must call PolicyAware.
- **Sidecar:** Separate policy process and non-Python access through explicit HTTP checks. The caller must honor the response; this is not transparent traffic interception.
- **Dedicated AI gateway:** Use when provider-compatible proxying, centralized key management, connection pooling, high-throughput scaling, or multi-region routing is required. PolicyAware can complement it with application-specific policy and tool governance.
- **Conversational orchestration:** Use NeMo Guardrails or another suitable framework for explicit multi-turn flows, branching, or topic steering. PolicyAware can enforce surrounding policy and tool permissions.
- **Validator catalog:** Use a validator framework when a broad collection of specialized schema, semantic, or domain validators is needed. Review each validator's maintenance, coverage, dependency footprint, data handling, and license.
- **GRC platform:** Use an enterprise GRC product for AI inventory, obligation management, control ownership, framework crosswalks, and executive reporting. PolicyAware technical evidence may be an input, but needs review and mapping.

## Stateful Conversation Checks

Session monitoring tracks configured counters, such as cumulative sensitive findings and repeated tool calls. The application must pass a stable session ID and call PolicyAware for the interactions being governed. These counters do not infer semantic drift or replace a dialogue-state model. The default monitor is process-local; see [Stateful Session Governance](Stateful-Session-Governance).

## Evidence Versus Compliance

PolicyAware records technical events such as policy decisions, matched rules, reason codes, and trace identifiers. Organizations must determine which controls those events support, retain supporting evidence, review gaps, and assess their overall obligations. A policy pack, scan report, or audit bundle is not proof of compliance.

Audit traces preserve policy provenance when the recorded decision came from an engine that supplies it. The fingerprint and optional human-managed revision help identify loaded content but are not a signature, approval record, or compliance mapping. Full request/response snapshots remain the default for compatibility; metadata mode omits payload bodies but still records trace-level identifiers. Use opaque IDs and configure retention/access controls.

## Performance And Scale

The SDK and HTTP sidecar are not equivalent to a production-validated high-throughput proxy. Benchmark the complete path under expected concurrency, including serialization, network hops, optional validators, storage, and provider calls. See [HTTP Sidecar Gateway](HTTP-Sidecar-Gateway), [Benchmarks](Benchmarks), and [Limitations And Scope](Limitations-And-Scope).

## Related Pages

- [Comparison](Comparison)
- [Security Boundaries](Security-Boundaries)
- [Audit and Observability](Audit-and-Observability)
- [Guardrails Integrations](Guardrails-Integrations)
