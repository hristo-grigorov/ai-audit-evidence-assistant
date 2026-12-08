# Portfolio release checklist

Status (2026-12-08): documentation and genuine visual evidence ready; local history screening completed; owner privacy decision and public release pending. A narrated video is optional for V1.0 and deferred to a subsequent portfolio update.

## Completed

- README reorganized for a technical portfolio audience, with implementation ownership, workflow comparison and actual results. Historical implementation notes retained in [implementation-history.md](implementation-history.md).
- Architecture, reproduction guide and [demo walkthrough](demo.md) documented.
- Six genuine, cropped/redacted screenshot assets committed, including the [full November review](../assets/t01-full-review.webp), [readable findings excerpt](../assets/t01-control-findings.webp) and [safe refusal](../assets/t05-safe-refusal.webp). These demonstration captures are distinct from the formal regression runs.
- Current-file pattern screening and documentation link checks completed. Native reference answers checked against the executed CSV. Raw runtime archives, raw evaluation exports and original screenshots remain private.

## Local history inspection (2026-12-08)

Evidence: owner-supplied terminal output from an authenticated local clone synchronized at commit 20435073455a46739f26d68bb851e2597f59c1c4.

| Check | Result |
|---|---|
| Available refs | Local main and origin/main; no tags listed |
| Gitleaks 8.30.1, git scan with --log-opts="--all" | 89 commits scanned; no leaks found |
| Gitleaks directory scan | No leaks found |
| Targeted historical text search for private campaign and environment URL patterns | No matches returned |
| Historical filename inventory | Expected source, documentation, sanitized records and image files; no raw runtime archives |
| Author/committer identities | Both GitHub noreply and a personal email observed; owner decision pending |
| Working tree | One untracked diagnostic DOCX, not present in historical filename inventory; move outside repository before release |

These are limited checks of the available local refs, file inventory and selected scanner rules. They are not a comprehensive security audit, do not establish that all possible secrets or image metadata are absent, and do not inspect every possible server-side ref. Do not commit the private terminal output or the personal email address.

## Required before switching visibility

- Owner decides whether historical personal email exposure is acceptable. If not, agree on a controlled metadata-history remediation plan before rewriting anything; existing commit hashes and links may change. Configure a GitHub noreply address for future local commits.
- Move the local diagnostic DOCX outside the working tree and verify a clean status. Synchronize any final documentation updates; rerun the redacted scans against the release candidate.
- Confirm final README, screenshots and public-facing material are appropriate to share; decide separately whether a license is desired.
- With explicit owner approval, change repository visibility and verify README, images and evidence links from a signed-out browser. Do not publish a live agent just to demonstrate the prototype.
- Record the final release version and milestone disposition.

## Deferred enhancement

Record and publish the narrated demonstration using [demo.md](demo.md). The existing actual screenshots and transcripts provide visual and textual evidence for V1.0; video is not a release blocker.

## Acceptance

Manual MVP acceptance passed: six regression cases and two repeatability checks. Native evaluation's 50% / 50% results and limitations remain disclosed. Public release is separate from manual engineering acceptance. No production deployment, automated approval or deterministic schema validation is claimed.
