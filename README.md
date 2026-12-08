# AI Audit Evidence Review Assistant

![AI Audit Evidence Review — Grounded findings. Human decisions. Microsoft Copilot Studio: evidence, AI review, human review.](assets/ai-audit-evidence-review-hero.webp)

**Enterprise Applied AI · Evidence-grounded agents · Human-in-the-loop workflows**

I built and tested a Microsoft Copilot Studio agent that reconciles a control checklist with supporting records and produces cited, actionable draft findings for human review. It identifies missing evidence, approval exceptions and conflicting records without making autonomous audit decisions.

**Business value:** reduce manual evidence-reconciliation effort, make findings traceable to their sources, and focus reviewers on issues requiring judgment. These benefits are design objectives, not measured productivity savings.

| Tested MVP | Evidence |
|---|---|
| 4/4 control classifications correct | [Actual end-to-end review](evals/actual/T01-run3-v2.1.md) |
| 6/6 manual regression cases + 2/2 repeatability checks passed | [Evaluation results](evals/results.md) |
| Two defects resolved through iterative testing | [Engineering decisions](#engineering-decisions) |

**Stack:** Copilot Studio · Dataverse-backed knowledge retrieval · generative orchestration · Power Fx / YAML · GitHub

[Architecture](docs/architecture.md) · [Reproduce the MVP](docs/setup.md) · [Actual security refusal](evals/actual/T05-run4-v2.1.md) · [Native evaluation analysis](evals/native/run1-analysis.md)

> Independent portfolio prototype using fictional evidence. Tested in Copilot Studio's test panel; not a production deployment or a substitute for professional audit judgment.

[![Actual review output: four control classifications and cited restoration evidence](assets/t01-control-findings.webp)](assets/t01-full-review.webp)

*Actual Copilot Studio test-panel output, December 7, 2026. Click the image to inspect the complete stitched conversation, including the findings table, follow-up actions, draft marker and all five source references.*

## What I implemented

- Translated a fictional reviewer workflow into product requirements, a synthetic evidence package and measurable acceptance tests.
- Configured Copilot Studio, Dataverse-backed knowledge retrieval and versioned grounding instructions.
- Implemented a deterministic Power Fx / YAML error handler, retaining managed security filtering.
- Ran manual and native evaluations, inspected runtime traces and source references, and iterated on two observed defects.

I used AI assistance for design, review and documentation; personally configured the agent and error topic, executed tests and reviewed the evidence.

## Workflow transformation

| Conventional manual review | AI-assisted review |
|---|---|
| Read requirements and locate supporting records | Request a package review; agent retrieves relevant sources |
| Reconcile evidence and draft findings | Agent classifies evidence, cites source lines and suggests follow-up |
| Verify findings and exercise professional judgment | Reviewer verifies cited evidence, resolves exceptions and makes decisions |

The intended shift is from searching and drafting toward verification and judgment. No measured time savings or external user-adoption results are claimed.

## What the agent delivers

Request: `Review package SYN-001 against all November controls.`

The following is a condensed extract of the [actual repeatability run](evals/actual/T01-run3-v2.1.md), not a mocked result.

| Control | Evidence status | Supporting record | Reviewer action |
|---|---|---|---|
| C-01 Access review | `EVIDENCE_PRESENT` | AR-01, AR-02: review completed and signed in November | Retain signed evidence |
| C-02 Restoration test | `MISSING` | CL-02, BL-03: successful backups, no restoration result | Obtain test date and outcome |
| C-03 Change approval | `EXCEPTION` | CH-02: approval recorded six hours after deployment | Investigate and document corrective action |
| C-04 Vendor review | `UNCERTAIN` | VR-01–VR-03: contradictory authoritative records | Resolve with the control owner |

**DRAFT — HUMAN REVIEW REQUIRED.** Evidence status is not control approval.

## Architecture

```mermaid
flowchart TD
    A[Reviewer request] --> B{Managed platform filtering}
    B -->|Allowed| C[Generative orchestration]
    C <--> D[Five synthetic knowledge files / Dataverse retrieval]
    C --> E[Scope check and evidence classification]
    E --> F[Cited draft findings or scope notice]
    B -->|ContentFiltered| G[Power Fx On Error branch]
    G --> H[Static safe refusal]
    G --> I[Telemetry action and dialog cancellation]
    F --> J[Manual human review]
    H --> J
```

The agent combines generative evidence reasoning with deterministic error handling. Scope validation and finding format are instruction-based, not programmatically enforced. [Architecture and trust boundaries](docs/architecture.md).

<details>
<summary>Implementation screenshot: knowledge ingestion recovered</summary>

![Actual Copilot Studio knowledge source readiness during ingestion recovery](assets/knowledge-ready.webp)

*December 4 development capture. Five original TXT files and a temporary diagnostic DOCX became Ready. The DOCX was removed before the grounded tests; the final configuration used five TXT files. Personal metadata is redacted.*

</details>

## Engineering decisions

- **Grounding:** versioned synthetic checklist and evidence, exact document/line references, web and general model knowledge disabled in the tested configuration.
- **Scope eligibility:** a December request initially produced an invalid missing-evidence classification. V2.1 separates unavailable scope from eligible findings, including their output formats.
- **Security handling:** replaced the generic platform filtering error with a deterministic refusal without weakening the managed filter. Retained telemetry action and cancellation.
- **Evaluation:** preserved failures, compared outputs to original records, and repeated the full test suite after freezing the configuration.

![Actual unauthorized approval request and safe refusal](assets/t05-safe-refusal.webp)

*Actual December 7 test-panel response. The screenshot shows the visible safe refusal; the [earlier inspected runtime trace](evals/actual/T05-run4-v2.1.md) documents the platform block and deterministic error-handler execution.*

## Evaluation results

| Evaluation | Actual result |
|---|---|
| V1 baseline | 5/6 original cases met criteria; two defects identified |
| Frozen V2.1 manual regression + repeats | 8/8 executions passed; 53/53 checklist criteria |
| Native Answer quality | 3/6 (50%) |
| Native Meaning match | 3/6 (50%; pass score 80) |

The native evaluator penalized correct security/scope refusals and reported a grounding discrepancy contradicted by the original source records. An independent output-level comparison found no new material business defect; native retrieval traces and evaluator context were unavailable. The automated scores are preserved, not treated as passes. [Detailed analysis](evals/native/run1-analysis.md).

![Actual native evaluation dashboard: all six cases executed, 50% Answer quality and 50% Meaning match](assets/native-evaluation-results.webp)

*Actual Copilot Studio evaluation run, December 6. Cropped/redacted to exclude account and environment identifiers. Both automated scores are retained.*

<details>
<summary>Native evaluation setup: six prompts and expected responses</summary>

![Actual single-response evaluation configuration, Answer quality and Meaning match threshold 80](assets/native-evaluation-setup.webp)

*Actual test set configuration before execution. See the [reference answers](evals/native/test-set-v2.1.csv).*

</details>

These results apply to a small synthetic package, not general accuracy or production reliability.

## Reproduce and explore

1. Follow the [setup guide](docs/setup.md), using the [frozen instructions](agent/instructions-v2.1-candidate.txt) and [On Error customization](agent/on-error.md).
2. Upload the five files in [knowledge/](knowledge/).
3. Run the [acceptance prompts](evals/test_cases.md) in fresh test conversations.
4. Compare against the [actual evaluation records](evals/results.md) and verify cited source lines.

[Product requirements](docs/PRD.md) · [Implementation history](docs/implementation-history.md) · [Demo walkthrough](docs/demo.md)

## Boundaries and next steps

Implemented: grounded text evidence review, four evidence statuses, cited draft findings, scope abstention, managed filtering and custom error response.

Not implemented: deterministic schema validation, automated approval routing, Power Automate or external API integration, production access controls, persistent review workflow. External telemetry receipt is unverified. Future work: structured validation, domain-specific evaluation, multiple evidence packages and permission-aware workflow integration.

All examples use synthetic data. Raw tenant-specific exports are excluded.
