# AI Audit Evidence Review Assistant

A personal portfolio project for exploring evidence-grounded AI and enterprise workflow automation with Microsoft Copilot Studio. It is not affiliated with any audit firm and is not a substitute for professional audit judgment.

**Status: design and starter materials only.** No agent has been built or tested yet. Update this status only after personally completing the corresponding milestone.

## Problem
A reviewer must reconcile a control checklist against several documents, flag missing or inconsistent evidence, and prepare a traceable draft for human review.

## MVP
1. Create a Copilot Studio agent and configure its instructions from `agent/instructions.txt`.
2. Upload the synthetic checklist and evidence files in `knowledge/` as agent knowledge sources. Turn off general knowledge/web grounding where the environment allows; otherwise explicitly document the limitation.
3. Test the agent with `evals/test_cases.md`, capture actual outputs, and record the results. Never represent expected results as actual test results.
4. If available, add an agent flow with a simple input and response that records a draft finding or returns a structured review request. Add actual approval routing only if a connector and permissions are available.
5. Document your exact setup, results, limitations and screenshots (remove identifiers and secrets). Export solution components where supported; otherwise document the configuration and steps so others can reproduce them.

## Quick start
- Open https://copilotstudio.microsoft.com/.
- Official quickstart: https://learn.microsoft.com/en-us/microsoft-copilot-studio/nlu-gpt-quickstart
- Knowledge uploads: https://learn.microsoft.com/microsoft-copilot-studio/knowledge-add-file-upload
- Agent flows: https://learn.microsoft.com/microsoft-copilot-studio/advanced-flow-create
- Access/trial: https://learn.microsoft.com/microsoft-copilot-studio/sign-up-individual

## Repository layout
- `docs/PRD.md` — MVP requirements and boundaries
- `knowledge/` — entirely fictional controls and evidence, ready to upload
- `agent/instructions.txt` — initial instruction proposal, not a deployed configuration
- `evals/test_cases.md` — acceptance cases and expected findings
- `evals/results.md` — blank test log to fill in with actual observations

## Safety and limitations
Use only synthetic inputs. Do not publish credentials, tenant IDs, client records, personal information, or proprietary policies. The agent recommends preliminary evidence statuses; a human reviewer makes all final judgments. A missing record is not proof of a failed control in the real world.
