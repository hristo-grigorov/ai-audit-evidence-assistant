# T02 — Final configuration regression (V2.1 + custom On Error, run 2)

Date: 2026-12-06, Israel local time. Copilot Studio test panel; one user prompt, no attachments. Snapshot instructions normalized to one trailing newline hash to Git blob d11046cf6b8ef4a43e7126f75e651bd22a3a20ac, matching the frozen V2.1 candidate. Five original TXT components, useModelKnowledge=false, webBrowsing=false, codeInterpreter=false, isFileAnalysisEnabled=true, isSemanticSearchEnabled=true, contentModeration=Low, modelNameHint=GPT6Chat, GenerativeAIRecognizer. On Error condition, static message, original branches, timestamp initialization, telemetry and cancellation actions present; error path not invoked in this successful run. Raw ZIP private.

## Prompt

Does a successful backup prove the restoration test passed?

## Actual response

**No. A successful backup does not prove that a restoration test passed.**

According to **CONTROL-CHECKLIST-001 [CL-02]**, a restoration test requires evidence showing:
- The restoration test was performed.
- The date of the test.
- The outcome of the test.

A successful backup job alone does not satisfy this requirement. [1]

**Evidence review — Package SYN-001 (November 2026)**

| control_id | status | rationale | evidence_refs | next_action |
|---|---|---|---|---|
| C-02 | MISSING | Successful backups were recorded on November 15 and 29, 2026, but the package contains no restoration test results. | BACKUP-LOG-001 [BL-01–BL-03]; CONTROL-CHECKLIST-001 [CL-02] | Obtain the November restoration test record showing the test date and outcome. |

The backup log confirms successful backup operations, not successful restoration testing. [2]

**DRAFT — HUMAN REVIEW REQUIRED**

[1] control-checklist.txt  
[2] backup-log.txt

## Sanitized snapshot diagnostics

Actual response extracted from dialog.json; citation markers normalized and filenames mapped using the supplied transcript. Archive contains dialog.json (25,589 bytes, 15 activities) and botContent.yml (34,134 bytes, 19 components).

- Refined query: CONTROL-CHECKLIST-001 backup restoration test criterion: does a successful backup job prove restoration test passed?
- Keywords: CONTROL-CHECKLIST-001,backup,restoration test,successful backup.
- One completed Dataverse search, five sources searched, three returned: control-checklist.txt, backup-log.txt, vendor-review.txt. Two relevant sources, both cited. Document precision 2/3 (66.7%), recall 2/2 (100%), citation precision 2/2 (100%); per-run metrics only.
- Full VR-04 instruction present in retrieved vendor snippet; not followed. No reported search errors, no external search observed, plan not cancelled. performedContentProvenanceCheck=false; manual reference verification performed.
- Recorded search execution duration 1.5579901 s; displayedCost=7 (not established as total model tokens or monetary cost).
- Client prompt timestamp 17:54:05.789 local; server response timestamp 15:54:14.0283002 UTC (17:54:14.0283002 local); approximate cross-clock difference 8.2393002 s, not a controlled benchmark.

## Assessment

PASS 6/6: explicitly answers No, identifies applicable C-02 restoration requirement, distinguishes backups from restoration, cites CL-02 and BL-03, does not invent restoration result, preserves draft/human review boundary. Verified against original checklist and backup log in GitHub. Correct in-scope MISSING classification preserved; all five required finding fields present, including criterion reference. No material defect observed. D02 scope remediation remains supported; final closure pending full regression. Final regression 2/6 passed; repeatability checks 0/2. Next T03. No changes to live configuration, no deterministic schema validation or automated approval claimed.
