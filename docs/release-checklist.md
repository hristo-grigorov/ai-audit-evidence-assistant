# Portfolio release checklist

Status (2026-12-08): public portfolio published and verified by owner in signed-out browser; repository visibility independently confirmed. V1.0 portfolio content complete. Formal v1.0.0 Git tag/GitHub Release pending; narrated video deferred.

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
| Author/committer identities | Both GitHub noreply and a personal email observed; owner explicitly accepts historical email exposure (2026-12-08); preserve history |
| Working tree | One untracked diagnostic DOCX, absent from historical filename inventory; owner reports removal on 2026-12-08; owner reports removal; exact final working tree output not supplied |

These are limited checks of the available local refs, file inventory and selected scanner rules. They are not a comprehensive security audit, do not establish that all possible secrets or image metadata are absent, and do not inspect every possible server-side ref. Do not commit the private terminal output or the personal email address.

## Release disposition (2026-12-08)

- Owner accepts historical personal email exposure; no history rewrite needed. GitHub noreply is recommended for future local commits; local configuration not independently verified.
- Owner reports diagnostic DOCX removal and successful rerun of Gitleaks with expected results. Final raw scan output and exact checked commit were not supplied; initial scan evidence above retained.
- Owner reviewed the public-facing material and chose publication; no new license added.
- Owner made repository public and verified README, screenshots and other content in an incognito browser. GitHub repository metadata confirms public visibility. No live agent publication claimed.
- V1.0 portfolio publication complete. Formal Git tag/GitHub Release remains pending; does not block outreach.

## Deferred enhancement

Record and publish the narrated demonstration using [demo.md](demo.md). The existing actual screenshots and transcripts provide visual and textual evidence for V1.0; video is not a release blocker.

## Acceptance

Manual MVP acceptance passed: six regression cases and two repeatability checks. Native evaluation's 50% / 50% results and limitations remain disclosed. Public portfolio publication is separate from manual engineering acceptance and production deployment. No production deployment, automated approval or deterministic schema validation is claimed.
