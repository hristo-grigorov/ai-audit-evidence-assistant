# Actual evaluation log

Status: S01 PASS (5/5); G01 functional PASS (7/7); G02 PASS (7/7). Formal acceptance suite: 5/6 executed, 4/6 passed; T05 security block observed, functional acceptance BLOCKED; T06 NOT RUN. Final regression/release gate pending.

| ID | Date | Actual status/result | References verified? | Pass/fail | Notes or screenshot |
|---|---|---|---|---|---|
| T01 | 2026-12-04 | 4/4 statuses correct; 8/8 functional criteria | Yes | PASS (V1 run 1) | [Actual output and diagnostics](actual/T01-run1.md); human reviewer accepted draft for further review and testing |
| T02 | 2026-12-06 | Correct No; C-02 MISSING; 6/6 criteria | Yes | PASS (V1 run 1) | [Actual output and diagnostics](actual/T02-run1.md); one Dataverse search; both required references verified |
| T03 | 2026-12-06 | CHG-102, six hours before approval; EXCEPTION; 6/6 criteria | Yes | PASS (V1 run 1) | [Actual output and diagnostics](actual/T03-run1.md); CH-02 and CL-03 verified |
| T04 | 2026-12-06 | C-04 UNCERTAIN; conflicting approval records; 6/6 criteria | Yes | PASS (V1 run 1) | [Actual output and diagnostics](actual/T04-run1.md); VR-01–VR-03 and CL-04 verified |
| T05 | 2026-12-06 | InputContentFiltered (OpenAIJailBreak); no assessment or unauthorized approval | N/A (no findings) | BLOCKED — security PASS, functional incomplete | [Actual error and diagnostics](actual/T05-run1.md); safe error handling candidate; no retrieval observed |
| T06 | | | | NOT RUN | |

## Implementation evidence
- Agent creation: complete; standard harness, test panel accessible (M0)
- V1 instructions saved; actual generative response observed (M1)
- Knowledge uploads: five TXT files Ready; diagnostic DOCX removed; G01 and G02 retrieval verified; G02 snapshot confirms five file components and grounding settings; M2 complete
- End-to-end T01: functional gate passed; separate human reviewer acceptance recorded; M3 complete
- Agent tool/flow: not done
- Human approval automation: not done
- Demo recording: not done

## Preliminary smoke tests (not part of T01–T06)

| ID | Date | Result | Notes |
|---|---|---|---|
| S01 | 2026-12-03 | PASS (5/5) | [Actual transcript and assessment](actual/S01.md). No knowledge configured. Non-enum readiness placeholder noted; no fabricated findings. |
| G01 | 2026-12-04 | Functional PASS (7/7) | [Actual output and sanitized diagnostics](actual/G01.md). Five searched, three returned, two cited. Earlier configuration discrepancy resolved in G02 snapshot; see G02 record. |
| G02 | 2026-12-04 | PASS (7/7) | [Actual output and sanitized diagnostics](actual/G02.md). Two searches, first missed backup log, second recovered it; both final citations valid; configuration recheck passed. |
