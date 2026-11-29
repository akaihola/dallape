---
depends-on: [7, 8]
---

# Document actual contracts and finish the existing release gate

Steward proposal from HAI-3, 2026-10-19. Goal: music; dallape is tier 3. Promotion and implementation remain for the steward to choose.

See [the architecture review](../2026-09-19-architecture-review-and-remediation-plan.md#status-2026-10-19), remediation step 8.

Original step 8, F9 and remaining F4/F5 validation. Continue deployment evidence in existing task [1]; do not repeat completed deployment or rewrite dated records as new passes.

## Acceptance criteria

- Separate root frontend-test commands, backend tests and the server terminal in README; record tested Node version and run commands from their stated directories.
- Document API parameters/fields/errors, protocol subset, partial streams, retry/playback fallback/cache behavior, operating limits, cookie policy, ephemeral yt-dlp state and rollback near existing sections.
- Record complete backend/frontend regression results and local tracker check, plus image checks on a suitable host. Preserve historical failed/blocked attempts and distinguish historical evidence from new results.
- In task [1], finish a real scale-to-zero cold start/loading-page check, and record remaining progressive playback, cross-origin and bounded-concurrency gates with image digest and cold/warm timings. Reuse existing exact full-transfer evidence where still applicable; state cookie mode if used.
- Same-origin serving supersedes a mandatory frontend/config.js endpoint switch; retain the fallback configuration/image before future switches. Keep the scanner WAF deployment in its existing issue, without duplicating it.

## Production metadata gate, 2026-11-01

Public Dallapé users still receive the older client, which discards backend
format details and can label downloads with catalog guesses. The metadata
implementation remains accepted in [the tracker]; this is a release gap, not a
reopened implementation task. No application behavior was changed in this
follow-up. The deployment record (history: `git show d63d8d4817548d9d9344464eb42be2649ee21f20:git show d63d8d4817548d9d9344464eb42be2649ee21f20:docs/tasks/1-scaleway-deployment.md`) now owns the dated observation and a concrete
post-release procedure, including success, failure and unexercised cases.

Owner: Antti, as the next authorized Scaleway release operator. The next event
is a separately authorized container release containing the accepted metadata
implementation and its compatible backend. After that release, Antti runs the
metadata verification procedure (history: `git show d63d8d4817548d9d9344464eb42be2649ee21f20:git show d63d8d4817548d9d9344464eb42be2649ee21f20:docs/tasks/1-scaleway-deployment.md`) and saves the release commit, image digest,
UTC time, public source comparison and browser/API observations in the deployment
record. Record this gate as passed only after the live checks succeed; local
fixture tests alone do not establish production behavior. Do not deploy as part
of this follow-up or start the image or public-service policy tasks here.

The 2026-11-01 agent recheck ran four frontend metadata tests and ten backend
contract cases successfully. One existing Starlette/AnyIO deprecation warning
remains. Those checks cover changed known-ID metadata, exact language-variant
IDs, names/MIME, missing values, estimates and the audio-only protocol allowlist.
They establish local regression coverage, not release completion.

T3's project scheduler returned no tasks on 2026-11-01, and the repository has
no release-event continuation hook. No automatic wake-up was registered. The
NixOS after-rebuild mechanism does not apply to a Scaleway container release.
Antti resumes this evidence check after the authorized release, in this thread
or in the release-gate work, and records the result in the deployment record.
No new decision or deployment authorization is requested now.

[the tracker]: ../../TASKS.md
