Tracker: [Dallapé work](../../TASKS.md).

# Review and correct image-publish instructions

Antti and future Dallapé release operators can follow the current deployment guide after a failed registry push and still redeploy the previous image. The guide names registry authentication as a prerequisite without showing how to prepare it. Review and repair that narrow operator path so a failed prerequisite, build or push prevents redeployment. This is documentation work with offline proof, not a release.

## Evidence and scope

The Firefox worker reported this gap on November 3, 2026, in its [existing thread]. Steward inspected [the current guide] on local main: its three separate build, push and redeploy commands have no failure guard. The other open release, cookie-policy and image-reproducibility tasks retain their gates. The Firefox fix still needs Antti's real-audio acceptance.

Review current repository records and the command semantics, then correct only the release instructions and necessary cross-references. Give the account/host prerequisites without private host names or credentials, explicit Bash invocation, registry login preparation using a hidden prompt or stdin, the existing Scaleway profile and NixOS comma invocation, and an ordered build/push/redeploy block that exits on failure. Use an existing authenticated setup; do not request, print or persist credential values. Preserve the Cloudflare Worker, WAF, production verification and rollback boundaries. Prefer one canonical procedure over duplicated commands. Mark dated observations as historical; do not claim a new release or repair of application behavior.

## Verification and completion

- Check Bash syntax for the documented block and run it with local command stubs only. Show successful ordering, then a failed login/preparation, failed build and failed push; each failure must prevent every later mutating step. Never invoke the actual remote commands as tests. Save concise output in this task record; no new general test framework is needed.
- Run the existing tracker checker and verify changed relative links. Inspect the final rendered Markdown/code fences. A documentation-only correction needs no audio suite or image build.
- Commit and merge only documentation plus this task's tracker lifecycle changes. Keep the worktree and branch. Leave this task completed but unchecked, with an honest handoff and the required receipt for the exact documentation checks; unrelated baseline failures belong separately, not as failed item checks.
- No registry login, image build/push, redeploy, service restart, live browser/audio test, Cloudflare edit, credential change or publication is authorized by this task. Offline stub proof establishes the instructions' failure behavior, not the service's deployed version.

Goal: music; tier 3. Expected work: about 20–30 minutes. Labels `steward` and `review` identify this bounded documentation review and correction under the existing review routing. The pacer launches it. The change is reversible with its documentation merge; keep Antti's protected main-thread acceptance gate if enrolled.

[existing thread]: t3-thread://v1/da2676e7-aa49-49f2-8533-df2d7586adde
[the current guide]: ../development.md#recorded-scaleway-deployment
