# Portfolio release checklist

Status: documentation consolidation complete; public release pending.

## Review completed on 2026-12-07

- README reorganized for a technical portfolio audience. Historical implementation notes retained in [implementation-history.md](implementation-history.md); actual test results and failed evaluations remain preserved.
- Architecture, setup and demo walkthrough documented.
- Screened 35 pre-existing text files identified from the starter inventory and baseline-to-main changes; no matches for the checked email, UUID, common credential-token or private campaign patterns. The new documentation was screened and its relative links checked against the repository inventory. This is a limited pattern-based review, not a comprehensive secret scan.
- Native evaluation reference answers checked against the executed CSV. Raw runtime archives, raw evaluation exports and original screenshots remain private.
- Repository remains private. No live agent publication or configuration change made.

## Required before switching visibility

- Capture a real test-panel demonstration (full November review and safe refusal), or a 60–120 second recording, using [demo.md](demo.md). Mask tenant/environment/agent IDs, browser URLs, accounts and conversation IDs. Do not use synthetic renderings as execution evidence.
- Review the complete reachable Git history locally, including author/committer metadata, historical files and other refs. Connector commit listing did not expose email metadata or full historical diffs, so this check is outstanding. From an authenticated local clone, run:

```sh
git pull --ff-only
git status --short
git log --all --format='%h %an <%ae> | %cn <%ce>'
git log --all --name-only --format= | sort -u
```

Inspect the output privately; use a history-aware secret scanner and review any findings. If private metadata or content must be removed, agree on remediation before rewriting history. A clean current tree does not prove the history is safe.

- Confirm no confidential materials, private identifiers or unapproved third-party content are present. Decide whether to add a license if reuse by others is intended.
- Review the final README and demo evidence; check all public links.
- Only after owner approval, change repository visibility and verify access from a signed-out browser. Do not publish a live agent merely to demonstrate the prototype.

## Acceptance

The repository is ready for public presentation only when the above checks are complete and real execution evidence is sanitized. Manual MVP acceptance has passed; the native evaluator's 50% / 50% results and limitations remain disclosed.
