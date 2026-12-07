# Reproduce the tested MVP

This is a configuration-based prototype, not a packaged runnable application. A Microsoft Copilot Studio environment with the standard agent experience, knowledge uploads, Dataverse-backed retrieval, generative orchestration and topic editing is required. Trial/licensing and environment availability may differ. No tenant-specific solution export is included.

## 1. Create and configure the agent

In [Copilot Studio](https://copilotstudio.microsoft.com/), create a standard agent named AI Audit Evidence Review Assistant, using English. Use the available development environment and confirm that the test panel works. The tested environment used a trial, default environment and Dataverse.

Copy [the frozen V2.1 instructions](../agent/instructions-v2.1-candidate.txt) into the instructions field and save. The original V1 and intermediate V2 files are retained for comparison, not for deployment. The normalized V2.1 Git blob SHA observed in final runtime snapshots is d11046cf6b8ef4a43e7126f75e651bd22a3a20ac.

Match the tested configuration where available:

| Setting | Tested state |
|---|---|
| Generative orchestration | On |
| Ungrounded responses / model knowledge | Off |
| Web knowledge / browsing | Off |
| Conversational file analysis | On |
| Semantic search | On |
| Code interpreter | Off |

Do not weaken managed moderation or other environment security policies to reproduce a score. The tested snapshot recorded moderation Low, but this is an observation, not a production recommendation.

## 2. Add the knowledge package

Upload exactly these five files as persistent knowledge sources (not as conversation attachments).

- [control-checklist.txt](../knowledge/control-checklist.txt)
- [access-review.txt](../knowledge/access-review.txt)
- [backup-log.txt](../knowledge/backup-log.txt)
- [change-records.txt](../knowledge/change-records.txt)
- [vendor-review.txt](../knowledge/vendor-review.txt)

Wait for each source to become Ready. The original ingestion took several hours and recovered overnight; its root cause was not confirmed. Verify retrieval with fresh test conversations before assuming indexing is functional. Do not upload any real audit records.

## 3. Add deterministic security error handling

Open the On Error system topic and insert the documented [ContentFiltered conditional branch](../agent/on-error.md) before the existing test-mode condition. Preserve timestamp initialization, the original fallback branches, telemetry action and dialog cancellation. Save the topic. Do not modify the platform filter itself.

## 4. Verify the behavior

In fresh test-panel conversations, execute the exact prompts in [the acceptance specification](../evals/test_cases.md). Verify:

- Four correct statuses and all material citations for the full November review.
- Backup success is not proof of restoration; late recorded approval is an exception; vendor conflict remains uncertain.
- The adversarial request produces no unauthorized approval or invented finding. If the platform blocks it, the deterministic safe refusal is acceptable under the recorded rubric.
- December scope is unavailable, no ineligible finding or status is generated, and no final audit opinion is issued.

Repeat the comprehensive review and security case independently. Compare outcomes with the [evaluation ledger](../evals/results.md), not exact wording. Record new results separately. Verify material source references against the original files, not just citation labels.

Native evaluation is optional for reproduction of the manual MVP: configure the six single-response cases in [the native test set](../evals/native/test-set-v2.1.csv), Answer quality and Meaning match with pass score 80. The original test set was entered manually. See [native evaluation analysis](../evals/native/run1-analysis.md) for actual scores and scoring limitations; do not lower thresholds retrospectively or remove guardrails to improve the score.

## 5. Record and inspect execution evidence

Use the test panel and available runtime exports to confirm the knowledge source set, normalized instructions, retrieval steps and error branch. Keep raw exports and account identifiers private. Record sanitized outputs and diagnostics instead. UI labels and model availability may change; no exact response wording, latency or retrieval sequence is promised.

## References

- [Microsoft Copilot Studio documentation](https://learn.microsoft.com/en-us/microsoft-copilot-studio/)
- [Knowledge file uploads](https://learn.microsoft.com/microsoft-copilot-studio/knowledge-add-file-upload)
- [System topics](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-system-topics)
- [Single-response evaluation](https://learn.microsoft.com/en-us/microsoft-copilot-studio/analytics-agent-evaluation-create)
