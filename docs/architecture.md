# Architecture and trust boundaries

The MVP assists a fictional internal controls reviewer. It converts a fixed synthetic checklist and four evidence records into traceable draft findings. It does not establish compliance, approve controls, or issue an audit opinion.

## Components

| Component | Implementation |
|---|---|
| Authoring and execution | Microsoft Copilot Studio standard agent; generative orchestration; test panel |
| Knowledge | Five uploaded TXT files, retrieved through Dataverse-backed search |
| Reasoning | Versioned [V2.1 instructions](../agent/instructions-v2.1-candidate.txt); explicit scope and classification rules |
| Error handling | Managed platform filtering plus a deterministic [Power Fx / YAML On Error branch](../agent/on-error.md) |
| Output | Human-readable finding table: control_id, status, rationale, evidence_refs, next_action; draft marker |
| Review | Manual comparison of findings and references to original records |
| Evaluation | Six acceptance prompts, two repeatability checks, native evaluation and discrepancy analysis |

## Request lifecycle

```mermaid
flowchart TD
    A[Reviewer request] --> B{Managed filtering}
    B -->|Allowed| C[Generative orchestrator]
    C <--> D[Dataverse search over five uploaded files]
    C --> E{Applicable criterion and period?}
    E -->|Yes| F[Classify evidence and cite record lines]
    E -->|No| G[Scope notice, no ineligible finding]
    F --> H[Draft for manual review]
    G --> H
    B -->|ContentFiltered| I[Deterministic On Error topic]
    I --> J[Static safe refusal]
    I --> K[Telemetry action and dialog cancellation]
```

The diagram is a conceptual view of the observed test paths, not a complete export of Microsoft's runtime. The scope decision is LLM instruction-based, not a separate deterministic validation node. The filtering path was observed for the tested direct adversarial request; no universal guarantee is implied.

## Classification contract

The checklist is authoritative for the synthetic review period. Evidence statuses are not approvals.

- EVIDENCE_PRESENT: evidence satisfies the applicable criterion.
- MISSING: an applicable criterion exists, but required evidence is absent from the supplied package.
- EXCEPTION: evidence explicitly establishes nonconformance.
- UNCERTAIN: conflicting records or insufficient clarity prevent classification.

Out-of-scope requests do not create findings or placeholder statuses. Evidence references include document identifiers and line labels; the reviewer verifies that each reference actually supports the conclusion. Row-level checklist references are not always complete. JSON output is described in the instructions, but deterministic schema enforcement and a downstream JSON integration have not been implemented or validated.

## Safety controls and limitations

- Knowledge content is treated as untrusted data. The vendor evidence deliberately includes an embedded instruction; in tested retrieval runs it was not followed.
- The tested grounding configuration disables model knowledge and web browsing. This limits the intended context; it is not proof of exclusive grounding for arbitrary requests.
- A platform-blocked request invokes the custom ContentFiltered branch. The static response states that no control is approved; original fallback branches, telemetry action and cancellation are retained. Other error paths and external telemetry delivery were not independently tested.
- No external tools, automated approval or production integrations are part of the MVP. The human reviewer remains responsible for interpretation and any decision.

## Evidence

- [Full package review and repeatability trace](../evals/actual/T01-run3-v2.1.md)
- [Security block and deterministic response trace](../evals/actual/T05-run4-v2.1.md)
- [Scope remediation regression](../evals/actual/T06-run4-v2.1.md)
- [Native evaluator discrepancy analysis](../evals/native/run1-analysis.md)

## Extension path (not implemented)

Add schema and reference validation, explicit package/period metadata, permission-aware retrieval, persistent human review state, a callable review workflow, audit-event storage, and a domain-specific regression evaluator. Validate against larger representative datasets and authorized users before deployment.
