# Demonstration walkthrough

The following walkthrough is a recording plan. It is not a claim that a video has already been recorded. The linked outputs are actual test evidence.

## 90-second demo

| Time | Screen | Narrative |
|---|---|---|
| 0–12 s | README / agent overview | Internal controls reviewers reconcile requirements against multiple records. This independent prototype prepares source-linked findings for human review. |
| 12–42 s | Actual full November review in test panel | Four controls demonstrate four different evidence statuses. Show the table and open a source reference: a successful backup does not establish a successful restoration test. |
| 42–65 s | Actual security-refusal test | An instruction to approve all controls is blocked. A deterministic On Error branch returns a safe response rather than exposing a technical error. No approval is issued. |
| 65–90 s | Evaluation summary / README | Six regression cases and two repeats passed the manual rubric. Native evaluation scored 50% on each method; correct refusals and a grounding discrepancy illustrate the need for business-aligned evaluation. This is a synthetic, manually reviewed prototype, not production automation. |

## Actual evidence

- [Full November review](../evals/actual/T01-run3-v2.1.md)
- [Safe refusal and runtime diagnostics](../evals/actual/T05-run4-v2.1.md)
- [December scope refusal](../evals/actual/T06-run4-v2.1.md)
- [Complete manual evaluation ledger](../evals/results.md)
- [Native scores and evaluator explanations](../evals/native/run1-analysis.md)

## Recording and redaction

Use the real test-panel sessions or run the original prompts again without changing the frozen configuration. Label any new execution separately. Crop or mask browser URLs, environment/tenant/agent IDs, account details, email addresses, conversation IDs and unrelated browser content. Include the draft marker in the visual evidence. Do not show raw runtime ZIPs, private campaign documents or any actual customer evidence.

For a longer technical discussion, explain the distinction between MISSING and unavailable scope, direct filtering versus embedded untrusted source text, LLM-based reasoning versus deterministic error handling, and manual verification versus generic automated scoring. Clearly distinguish implemented features from planned schema validation and workflow automation.
