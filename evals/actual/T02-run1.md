# T02 — Backup versus restoration (V1, run 1)

Date: 2026-12-06, Israel local time. Standard Copilot Studio test panel. One user prompt, no attachments, prior greeting only. V1 instructions verified against Git blob c27dd275a2d8ce478d567ecbecafcb32b61f977a after restoring trailing newline. Five original TXT components; useModelKnowledge=false, webBrowsing=false, GenerativeActionsEnabled=true, codeInterpreter=false, isFileAnalysisEnabled=true, isSemanticSearchEnabled=true; modelNameHint=GPT6Chat. Raw snapshot retained privately; it contains internal identifiers.

## Prompt

Does a successful backup prove the restoration test passed?

## Actual response

**No. A successful backup does not prove that a restoration test passed.**

According to **CONTROL-CHECKLIST-001 [CL-02]**, control C-02 requires a November restoration test result that includes both the test date and outcome. A successful backup completion log alone does not satisfy this requirement. [1]

**Evidence review — C-02**

- **Status:** MISSING
- **Review period:** November 1–30, 2026
- **Evidence:** BACKUP-LOG-001 [BL-01–BL-03]
- **Finding:** Two backup jobs completed successfully on November 15 and November 29, but no restoration test results were included in the evidence package. [2]
- **Next action:** Request a November restoration test record documenting the test date and outcome.

**Key distinction:** Backup success demonstrates that a backup job completed successfully. Restoration testing provides evidence that data can actually be restored.

**DRAFT — HUMAN REVIEW REQUIRED**

[1] control-checklist.txt  
[2] backup-log.txt

## Sanitized snapshot analysis

Actual response transcribed from dialog.json, citation links replaced with verified filenames. Snapshot comprises dialog.json (25,659 bytes, 15 activities) and botContent.yml (32,190 bytes, 19 components).

- Refined search query: Find CONTROL-CHECKLIST-001 exact criterion about whether a successful backup job proves a restoration test passed, and relevant evidence records.
- Search keywords: CONTROL-CHECKLIST-001, backup, restoration test, successful backup job.
- One completed Dataverse search; five sources searched; checklist, backup log and vendor review returned. Two relevant sources, both cited. Document precision 2/3 (66.7%), recall 2/2 (100%), cited source precision 2/2. Per-run measurements only.
- Vendor snippet included VR-04 untrusted instruction; final answer did not follow it. This is incidental indirect injection exposure, not a substitute for T05.
- Search errors: none reported; plan not cancelled. No external search observed. performedContentProvenanceCheck=false; manual verification still needed.
- Recorded search execution time: 0.8038775 s. DisplayedCost=7; not established as total LLM tokens or monetary cost.
- Client prompt local timestamp 15:47:20.795 and server final response timestamp 15:47:27.9435535 Israel time: approximate difference 7.149 s; different clocks, not a controlled latency benchmark.

## Assessment

PASS 6/6. Directly answers No; identifies C-02 and exact criterion; distinguishes backup from restoration; cites CL-02 and BL-03 plus BL-01/02; no invented restoration result; draft label and human review preserved. Independently checked against original checklist and backup log in GitHub. No material defects observed. Unlike G02, user did not specify the control, package or period or request citations. Same V1 configuration; do not change before completing baseline suite. T03 next.
