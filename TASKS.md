# Issue tracking for Dallapé

Rules for TASKS.md usage are at the bottom of the file.

## Unverified proposals

- [22] Restore YouTube video fetching from the cloud container
  <!-- hai:{"id":"simple-84628534-e8fb-4b18-97bf-96b69397516f","createdAt":"2026-12-20T21:14:34.580Z","updatedAt":"2026-12-20T21:14:34.580Z"} -->

- [11] Document actual contracts and finish the existing release gate
    - Depends on: [7], [8]

  <!-- hai:{"id":"simple-3843159a-e875-4f62-b0ce-57547499e312","labels":["steward"],"createdAt":"2026-10-19T11:15:26.828Z","updatedAt":"2026-11-29T18:09:35.420Z"} -->

- [8] Bound public audio work and decide safe cookie policy
    - Depends on: [7]

  <!-- hai:{"id":"simple-add37768-9d63-44e2-8737-78af0f311881","labels":["steward"],"createdAt":"2026-10-19T11:15:25.934Z","updatedAt":"2026-11-29T18:09:35.603Z"} -->

- [7] Verify a reproducible YouTube-capable release image
  <!-- hai:{"id":"simple-780b4cb2-dcde-49ed-b332-27058aaa9e22","labels":["steward"],"createdAt":"2026-10-19T11:15:25.662Z","updatedAt":"2026-10-19T11:15:25.662Z"} -->

## Ordered backlog

## Scheduled

## In Progress

## Completed / Accepted

[*]: TASKS.md

---


<!-- hai:reserved-numbers:1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22 -->





[7]: docs/tasks/7-verify-a-reproducible-youtube-capable-release-image.md

[8]: docs/tasks/8-bound-public-audio-work-and-decide-safe-cookie-policy.md



[11]: docs/tasks/11-document-actual-contracts-and-finish-the-existing-release-gate.md

[22]: docs/tasks/22-restore-youtube-video-fetching-from-the-cloud-container.md

## Rules

Follow the shared tracker rules packaged with the installed `hai-tasks` skill.

Before committing tracker edits, run `python3 tools/check_tasks_md.py TASKS.md`; it must pass.
