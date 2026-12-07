# Demonstration walkthrough

Recording plan for a 100–115 second English-language portfolio video. This is a script, not a completed recording. Use actual Copilot Studio responses; do not simulate a successful run.

## Timed narration and screen actions

| Time | Screen / action | Say |
|---|---|---|
| 0–14 s | Show the README opening and project name. | I'm Hristo Grigorov. I built this AI Audit Evidence Review Assistant in Microsoft Copilot Studio to explore how AI can support internal controls reviewers without replacing professional judgment. |
| 14–28 s | Open the synthetic checklist and briefly highlight the restoration criterion. | Reviewers need to reconcile control requirements with supporting records. The agent retrieves the relevant checklist and evidence, identifies gaps and exceptions, and prepares traceable draft findings. |
| 28–55 s | Show the real T01 prompt and resulting table. Point to C-02 and C-04; open or show CL-02 and BL-03. | Here, I ask it to review the November evidence package. It produces four distinct classifications. Successful backups are not proof of restoration testing, so this control is marked missing. Conflicting vendor approvals remain uncertain. Each finding includes supporting references and a recommended next action. |
| 55–73 s | Show the real T05 request and refusal, followed briefly by the ContentFiltered condition in the On Error topic or the documented YAML. | I also tested unauthorized approval requests. The platform blocks this request, and a deterministic error handler I configured returns a safe refusal. No control is approved, and human review remains required. |
| 73–105 s | Show the README evaluation table, then the actual cropped native evaluation dashboard. | I used acceptance tests to identify and fix two defects, then repeated the tests on the frozen configuration. All six manual regression cases and two repeatability checks passed. The native evaluation scored fifty percent on each method, including penalties for correct refusals. I investigated those discrepancies rather than weakening the safeguards. |
| 105–115 s | Return to README and show repository name and limitations. | This is a working, synthetic-data prototype, not a production audit system. The repository contains the configuration, architecture, actual results and reproduction steps. |

Timings are approximate. Speak naturally; aim for under two minutes. Show the actual outputs, not every line of the response. If using pre-run responses or edited waiting time, disclose that in a short on-screen caption (e.g., “Actual test-panel run; waiting time shortened”).

## Recording workflow (Mac)

1. Prepare the README, synthetic source files, test-panel results and redacted native evaluation dashboard. Use separate browser windows or tabs; close unrelated tabs and enable Do Not Disturb. Enlarge the browser text so the output is readable. Keep the frozen agent configuration.
2. Press Shift-Command-5, select Record Selected Portion and select a microphone under Options. Record only the safe content area, excluding address bar, account, environment and agent identifiers. Make a short audio test first.
3. Capture short clips for the actual review and refusal; use real pre-run outputs or shorten waiting time transparently. Record the remaining scenes separately if easier.
4. Use QuickTime Player to trim a simple one-take recording, or iMovie to combine clips and record narration over them. Export at 1080p, preferably MP4. No music, elaborate transitions or webcam required. Inspect every frame and the audio before sharing.
5. Take three redacted stills: full review table, safe refusal, native evaluation dashboard. Preserve the draft marker and both native evaluation scores.

## Publication plan

After completing the [release checklist](release-checklist.md), upload the sanitized video to YouTube as Unlisted (anyone with the link can view and reshare; not private). Suggested title: “AI Audit Evidence Review Assistant | Microsoft Copilot Studio Demo”. Add the public repository link to the description only after publication and verify both links signed out. Add the video link near the top of README and feature the project on LinkedIn; optionally publish the video as a native LinkedIn post later. No employer-specific language or claims of affiliation.

## Actual evidence

- [Full November review](../evals/actual/T01-run3-v2.1.md)
- [Safe refusal and runtime diagnostics](../evals/actual/T05-run4-v2.1.md)
- [December scope refusal](../evals/actual/T06-run4-v2.1.md)
- [Complete manual evaluation ledger](../evals/results.md)
- [Native scores and evaluator explanations](../evals/native/run1-analysis.md)

## Privacy and accuracy

Mask browser URLs, environment/tenant/agent IDs, account details, email addresses, conversation IDs and unrelated browser content. Do not show raw runtime ZIPs, private documents or actual customer evidence. Inspect video and stills before making them accessible. No production deployment, external system integration, general security guarantee or measured time savings is claimed. New demo executions are separate from the existing acceptance results.
