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

## Documentation result, 2026-11-03

Antti and future release operators now have one [image-publish procedure]
that stops before later operations when preparation, login, build or push fails.
Previously the separate commands could redeploy the old registry image after
a failed push. The procedure now states the deployment account and host
requirements, uses a hidden registry password prompt and an explicit Bash
process, and retains the existing Scaleway profile and NixOS comma invocation.
The [deployment record] links to that procedure instead of repeating the
build/push sequence.

This changes documentation only. No credentials were accessed, no real login,
build, push or redeploy ran, and no application behavior or live configuration
was changed. Worker/WAF operations, rollback evidence and production verification
retain their separate boundaries. The release-image, public-service policy and
release-gate work remains open; Firefox real-audio acceptance remains Antti's.

The review read the repository's deployment, release-image, cookie-policy,
release-gate and Firefox task records. The September 26 and November 1, 2026
observations remain explicitly historical. Bash's local `help set`, the
[Podman login reference] and [Scaleway container reference] support the command
semantics. Registry user `nologin` also matches the existing drum-transcribe
recovery documentation. Reading these records did not verify any live service.

### Offline Bash proof

Run the following Python block from the repository root. It extracts the actual
documented release block, checks both levels of Bash syntax and runs that block
with an isolated PATH containing only Bash and local Podman/comma stubs. Exact
argument and call-order comparisons catch accidental changes to the target,
profile or build context. No real provider command or credential store is
reachable through that PATH. The login stub tests failure propagation, not
password masking, authentication or provider availability.

<details>
<summary>Reproducible syntax and local-stub check</summary>

```python
from pathlib import Path
import re
import shlex
import shutil
import subprocess
import tempfile

guide = Path("docs/development.md").read_text()
section = guide.split("### Publish an image after release authorization\n", 1)[1]
block = re.search(r"```bash\n(.*?)\n```", section, re.S).group(1)
argv = shlex.split(block)
assert argv[:4] == ["bash", "-euo", "pipefail", "-c"] and len(argv) == 5
bash = shutil.which("bash")
for source in (block, argv[4]):
    subprocess.run([bash, "-n", "-c", source], check=True)
print("Bash syntax: outer invocation and inner body PASS")

container = "3e5fe326-ad5a-4389-b8b8-e7fc9fccc7a1"
image = "rg.fr-par.scw.cloud/dallape/app:latest"
calls = [
    "podman info",
    f", scw container container get {container} region=fr-par --profile drum-transcribe",
    "podman login --username nologin rg.fr-par.scw.cloud",
    f"podman build -f deploy/Dockerfile -t {image} .",
    f"podman push {image}",
    f", scw container container redeploy {container} region=fr-par --profile drum-transcribe",
]
stages = ["prepare", "profile", "login", "build", "push", "redeploy"]
with tempfile.TemporaryDirectory(prefix="dallape-publish-proof-") as directory:
    root = Path(directory)
    bin_dir = root / "bin"
    bin_dir.mkdir()
    (bin_dir / "bash").symlink_to(bash)
    for name in ("podman", ","):
        stub = bin_dir / name
        stub.write_text(f"#!{bash}\n" + '''
call="${0##*/} $*"
printf '%s\n' "$call" >> "$STUB_LOG"
if [[ "$call" == "$FAIL_CALL" ]]; then exit 41; fi
''')
        stub.chmod(0o700)
    for name in ("deploy/Dockerfile", "backend/uv.lock"):
        path = root / name
        path.parent.mkdir(exist_ok=True)
        path.touch()
    log = root / "calls.log"

    def run(label, fail_call, expected, code):
        log.write_text("")
        env = {"PATH": str(bin_dir), "STUB_LOG": str(log),
               "FAIL_CALL": fail_call, "SHELL": bash, "LANG": "C"}
        result = subprocess.run([bash, "-c", block], cwd=root, env=env,
                                capture_output=True, text=True, timeout=5)
        observed = log.read_text().splitlines()
        assert result.returncode == code, (label, result.returncode, result.stderr)
        assert observed == expected, (label, observed)
        order = " -> ".join(stages[:len(observed)]) or "no commands"
        print(f"{label}: exit {code}; {order}; PASS")

    run("success", "", calls, 0)
    for index, stage in enumerate(stages):
        run(f"failed {stage}", calls[index], calls[:index + 1], 41)
    (root / "deploy/Dockerfile").unlink()
    run("missing checkout", "", [], 1)
    (root / "deploy/Dockerfile").touch()
    (root / "backend/uv.lock").unlink()
    run("missing lockfile", "", [], 1)
    (root / "backend/uv.lock").touch()
    for name in ("podman", ","):
        path = bin_dir / name
        path.rename(bin_dir / "disabled")
        run(f"missing {name}", "", [], 1)
        (bin_dir / "disabled").rename(path)
```

</details>

### Ownership and acceptance

Delivering main thread: [image-publish documentation review]. No child or
supporting thread was created. Keep this main thread unsettled until Antti
accepts the documentation correction; settling it records acceptance, not
release authorization or acceptance of Firefox audio behavior. Keep the
tracker checkbox unchecked until then. Keep the task branch and worktree.

[image-publish procedure]: ../development.md#publish-an-image-after-release-authorization
[deployment record]: 1-scaleway-deployment.md
[Podman login reference]: https://docs.podman.io/en/latest/markdown/podman-login.1.html
[Scaleway container reference]: https://www.scaleway.com/en/developers/cli/container
[image-publish documentation review]: t3-thread://v1/21d0c653-abf2-4cab-86d6-017eee69fb73

### Checks before merge

The agent ran the embedded Bash proof, the existing tracker checker and
`git diff --check`. All passed. The Markdown check rendered the three changed
documents with Pandoc, confirmed that Bash/Python fences remained code blocks,
and resolved all five added relative links, including heading fragments.
The agent visually inspected the rendered release procedure, deployment-record
cross-reference and task record, with the Python proof expanded, using T3's
HTML preview. No browser connected to the application.

The local documentation checks were short, lightweight commands; no build,
audio suite or long-running local job was needed. The receipt below records
fresh checks after merging, including resource measurements for each recorder
invocation. Its commands contain the proof and link-check logic, so no new
repository test framework or external test-script dependency is required.

### Checks at the merged documentation commit

The documentation is committed and merged on local `main`. No publication or
release took place. Antti can now review a guarded procedure; production and
Firefox audio behavior remain unverified by this task. No operational action
or agent-owned repair remains for this documentation correction.

Base commit: `8c2ab091118703bd509931c26cea9e1cbcac4fb0`. Delivery commit (the only one, oldest
first): `06690ae8b344b62ca25f6cbf13589e2211f82cf3`. The start move was `8c2ab09`.
Checks ran from the clean [retained task worktree] at the delivery commit.
The feature branch remains attached there and is retained. No shared checkout
was detached. The [receipt] records the exact commands, dependency hashes and
native delivering thread/run identity. It has no acceptance verdict.

- **bash-and-stubs:** Bash syntax and 11 isolated stub scenarios passed.
  Failed preparation, profile access, login, build and push reached no later
  command. Missing checkout, lockfile, Podman or comma reached no stub.
- **tracker:** `python3 tools/check_tasks_md.py TASKS.md` passed.
- **markdown-links-and-rendering:** Pandoc preserved the three documents'
  code fences and resolved five added relative links and their headings.
  The unchanged merged content is the rendered content inspected above.
- **documentation-scope:** literal base/delivery Git hashes prove only the
  guide, deployment cross-reference and this task record changed;
  `git diff --check` passed. Later completion bookkeeping is outside that range.

Concise terminal output from the recorded offline proof:

```text
Bash syntax: outer invocation and inner body PASS
success: exit 0; prepare -> profile -> login -> build -> push -> redeploy; PASS
failed prepare: exit 41; prepare; PASS
failed profile: exit 41; prepare -> profile; PASS
failed login: exit 41; prepare -> profile -> login; PASS
failed build: exit 41; prepare -> profile -> login -> build; PASS
failed push: exit 41; prepare -> profile -> login -> build -> push; PASS
failed redeploy: exit 41; prepare -> profile -> login -> build -> push -> redeploy; PASS
missing checkout: exit 1; no commands; PASS
missing lockfile: exit 1; no commands; PASS
missing podman: exit 1; no commands; PASS
missing ,: exit 1; no commands; PASS
```

All four recorder invocations returned exit 0 and recorded `pass` at
`06690ae8b344b62ca25f6cbf13589e2211f82cf3`. No required check was
failed, skipped, stopped or unavailable. No application suite or live test was
required or run. A preliminary renderer assertion treated literal backticks
inside the Python example as unclosed fences; the assertion was corrected to
inspect content outside rendered code blocks before the passing recorded run.

### Recorder resource measurements

Each row measures this command with the row's check ID, run from the clean
worktree. The guard admitted one command at a time, monitored available memory
and swap, and imposed a 180-second timeout. These resource measurements contain
no command output; the check results are above.

```bash
uv run /home/agent/my-knowledge/agents/steward/scripts/check-evidence.py record /home/agent/.local/state/kandev-pacer/t3/evidence/197ab248cb5f2ee704f4c722a4a0621d57fc5b943530b4a702319c286df4d4c7.evidence.json 'dallape [18]' <check-id>
```

| Check ID | Outcome | Wait (s) | Admission MiB | Final MiB | Start swap MiB | Swap growth MiB | Elapsed (s) | Exit |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| bash-and-stubs | started at once | 0.0 | 54759.8 | 54764.6 | 412.5 | 0.0 | 0.2 | 0 |
| tracker | started at once | 0.0 | 54994.3 | 54989.6 | 412.5 | 0.0 | 0.1 | 0 |
| markdown-links-and-rendering | started at once | 0.0 | 54989.0 | 54761.3 | 412.5 | 0.0 | 1.3 | 0 |
| documentation-scope | started at once | 0.0 | 54768.9 | 54777.9 | 412.5 | 0.0 | 0.2 | 0 |

Antti is the next actor: review the linked publishing procedure and the offline
proof, then settle the protected main thread to accept this documentation
correction. No supporting threads exist. Acceptance does not authorize a
release or satisfy the separate production/Firefox audio gates. The completion
commit leaves the task unchecked in Completed / Accepted.

[retained task worktree]: http://tinni/.t3/worktrees/dallape/pacer-18-review-and-correct-dallape-image-publish-instructions-21d0c653/?f
[receipt]: 18-review-and-correct-dallap-image-publish-instructions.evidence.json
