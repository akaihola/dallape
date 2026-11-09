---
title: Validate Scaleway Serverless Containers deployment
---

# Scaleway deployment validation

For a new, separately authorized image release, follow the canonical
[image-publish procedure]. The dated plans and results below are historical;
they do not establish the current deployed version. Keep production checks,
Worker/WAF changes and rollback within their separate authorization boundaries.

## Thirty search matches (2026-11-08)

Drumless searchers now receive up to 30 YouTube choices, replacing the six
shown by the preceding release. Antti requested incremental search and more
scrollable matches. The agent merged
`7222b71f6cdbad153fdbff9a855babd70cc0afca` after 77 backend tests and the
frontend Node checks passed on atom. The image was built and pushed by
akaihola@atom, and the existing container became ready at 20:25:08 UTC:
`sha256:6d7d513ca5b9c26f9cd6e633d500aaf01aa2fb7948dc82539b0402119044ecbf`.

Drumless's dependent web release followed at 20:25:52 UTC. A read-only live
query through its search form returned 30 Herbie Hancock Cantaloupe Island
choices; no result was selected and no cloud song was added. The bounded
phone/desktop region and one-second typing delay were checked there. The
preceding image is tagged `app:before-incremental-20261108`; its image
identity, baked-in lockfile and frontend configuration are retained in
[the incremental-search rollback directory]. [Combined search evidence]
contains screenshots, check outputs, hashes and release receipts.

Next owner: Antti tests and accepts the combined search enhancement in the
original Drumless deployment thread. The agent records acceptance or fixes
reported defects. Full-audio and cold-start release gates were not repeated
for this result-count change; their existing tasks remain open. No Worker,
WAF, secret or container-setting change was made.

[the incremental-search rollback directory]: http://atom/prg/drum-transcribe/.cache/playback-search/?f
[Combined search evidence]: http://tinni/prg/drum-transcribe/.claude/verify-live/2026-11-08-ready-part-search/?f

## Search release (2026-11-08)

Drumless test users can now search YouTube through Dallapé. Antti authorized
release to give test users access as soon as possible. The agent released
commit `0a5912b` from akaihola@atom after the backend and frontend checks.
Image `sha256:54e3cbec84474677446d5ca355aff18b312dd374715a431e66ea11e09dd20c17`
was pushed and the existing container reported ready at 13:30:29 UTC.
Health answered 200; public search returned six results in 1.83 s. Drumless
was then released and displayed those results on its phone form.

The preceding image is retained on atom as `app:before-search-20261108`,
with its digest, baked-in lockfile and frontend configuration in the
[search rollback directory]. The Worker, WAF and container settings were
not changed. Full-audio and cold-start gates were not repeated for this
additive endpoint and remain in their existing tasks. [Search evidence]
contains the measurements and screenshots. User acceptance remains pending.

[search rollback directory]: http://atom/prg/drum-transcribe/.cache/search-release/?f
[Search evidence]: http://tinni/prg/drum-transcribe/.claude/verify-live/2026-11-08-search/?f

## Goal and acceptance criteria

Deploy the whole app (frontend and API from one container) to Scaleway
Serverless Containers, which charges no egress, behind a Cloudflare loading
Worker, following drum-transcribe's `plokkaus.vempai.men` setup. Audio is
streamed through, never stored, so nothing is lost when the container scales
to zero. Validate yt-dlp against YouTube from Scaleway IPs, full audio
streaming through the Cloudflare proxy and the cold-start loading page.

## Plan (2026-09-26)

In the repository (done):

- `deploy/Dockerfile` builds from the repository root and copies
  `frontend/` next to the backend, so the container serves the page and
  `/api/*` on one origin; `frontend/config.js` stays empty.
- `GET /api/health` is a cheap, side-effect-free probe for the loading page.
- `deploy/cloudflare/worker.js` and `wrangler.toml` (Worker
  `dallape-front`, route `dallape.vempai.men/*`) show a "Starting up…" page
  for page loads not answered within 2.5 s, the same code as
  drum-transcribe's `plokkaus-front` except the probe URL and styles.

On a host with Scaleway and Cloudflare credentials (atom, like
drum-transcribe), done 2026-09-26 (see "Result (2026-09-26)"):

1. Scaleway (region `fr-par`): create a registry namespace `dallape`, a
   containers namespace `dallape` and a container `app` with the settings
   listed under "Container assumptions" below, except that
   `ALLOWED_ORIGINS` is no longer needed for the frontend. The image was built,
   pushed and deployed; use the [image-publish procedure] for future releases.
   Check `/`, `/api/health` and one
   `/api/formats` + full `/api/audio` on the container's own
   `*.functions.fnc.fr-par.scw.cloud` URL.
2. Add `dallape.vempai.men` as a custom domain on the container, then
   create a CNAME `dallape` in the `vempai.men` zone pointing at the
   container endpoint, first "DNS only" so Scaleway can issue its
   certificate, then "Proxied" (zone SSL mode is already "Full").
3. `cd deploy/cloudflare && npx wrangler@4 deploy` with a token that can
   edit Workers and DNS for `vempai.men` (drum-transcribe's
   `.secrets.cloudflare.env` on atom already has one).
4. Via the Cloudflare API, create the no-Worker route
   `POST /zones/<zone>/workers/routes` `{"pattern": "dallape.vempai.men/api/*"}`
   and set `request_limit_fail_open: true` on the main route.
5. Verify in a browser: a cold start shows the loading page and reloads into
   the app; formats load; a long track streams completely and plays.

Cloudflare limits to keep in mind: an origin must send its first byte within
100 s (error 524), which a streamed `/api/audio` does after one extraction;
and Cloudflare caches `.js`/`.css` by default, so purge the cache (or wait)
after deploying frontend changes. `/api/audio` has no file extension and is
not cached. Rollback: set the DNS record back to "DNS only".

## Result (2026-09-26)

Steps 1–5 are done: 1–4 on atom, and the loading page in step 5 was
checked by hand (see "Cold start" below). The app runs at
https://dallape.vempai.men/.

Credentials: the existing Scaleway CLI profile `drum-transcribe` on atom
(`~/.config/scw/config.yaml`). Its user API key targets the account's only
project, which is named `dallape`, and drum-transcribe's resources live in the
same project. No new project or API key was created. Cloudflare: the token in
drum-transcribe's `.secrets.cloudflare.env` on atom.

### Resources

Scaleway, region `fr-par`, project `dallape`
(`3bb36115-95a5-4ccf-9436-d39ab212fe62`):

| Resource | Name | ID |
|---|---|---|
| Registry namespace | `dallape` (private, `rg.fr-par.scw.cloud/dallape`) | `cb2eb80b-43db-4c86-bf2c-4d40fbec1f57` |
| Containers namespace | `dallape` | `cdc246d5-e759-46a2-88ed-a4e6014665b4` |
| Container | `app` | `3e5fe326-ad5a-4389-b8b8-e7fc9fccc7a1` |
| Custom domain | `dallape.vempai.men` | `454bbc45-b05e-4bd2-a96e-ae06d4ed22e4` |

Container settings: image `rg.fr-par.scw.cloud/dallape/app:latest`, public,
HTTP/1, port 8080, sandbox v2, 1 GB RAM (`memory-limit-bytes=1GB`; the CLI
refuses plain byte counts), 560 mvCPU, `min-scale=0`, `max-scale=2`,
`scaling-option.concurrent-requests-threshold=20`, timeout 900 s. No
environment variables: `ALLOWED_ORIGINS` keeps its default `*`, because the
frontend is same-origin. Container URL:
https://dallapecdc246d5-app.functions.fnc.fr-par.scw.cloud

Cloudflare, zone `vempai.men` (`3fa2d208da5e2dfccce10a401b4036fa`):

| Resource | Details | ID |
|---|---|---|
| DNS record | CNAME `dallape` → `dallapecdc246d5-app.functions.fnc.fr-par.scw.cloud`, proxied, TTL 300 | `511874a27742fc3cb559fa849812ae03` |
| Worker | `dallape-front`, first version `d39480dd-3b36-4b39-b542-e254f0977513` | — |
| Route | `dallape.vempai.men/*` → `dallape-front`, `request_limit_fail_open: true` | `bc65668c41f04760bfeffdfc7e821da6` |
| Route | `dallape.vempai.men/api/*` → no Worker | `4e9caeaff4ec408fb7a166a1ed9bcb1d` |

Order used: the CNAME was created as "DNS only". The Scaleway domain then
became `ready` within about 10 s, and its certificate verified over plain
DNS. Only after that was the record switched to "Proxied".

### Checks

Test videos: "Me at the zoo" (`jNQXAC9IVRw`, 19 s), Big Buck Bunny
(`aqz-KE-bpKQ`, 10:35) and "Muti Conducts Beethoven 9" (`rOjHhS5MtvA`,
1:21:23).

- yt-dlp works from Scaleway's IPs without cookies. Every `/api/formats` call
  succeeded, and no bot check was hit.
- On the container URL: `/` 200 in 0.2 s, `/api/health` 200 in 0.14 s,
  `/api/formats` 1.8–3.2 s. Full `/api/audio` of Big Buck Bunny, formats 251
  and 140: 10 202 210 and 10 271 496 bytes, exactly the formats' `filesize`.
  First byte after 2.1 s, total 3.6 s, correct `Content-Type`,
  `Content-Length` and `Content-Disposition` (with `N kbps`).
- Through Cloudflare (`dallape.vempai.men`): `/api/formats` 1.6–1.8 s. The Big
  Buck Bunny 251 stream is byte-identical to the direct download
  (`cf-cache-status: DYNAMIC`). The 81-minute Beethoven track, format 251,
  streamed all 81 817 121 bytes with first byte after 1.9 s and total 14.8 s.
- Browser (headless Chromium via Playwright, on atom): the page loads, and
  picking "Opus 160 kbps" on the Beethoven video downloads the full 78.0 MB
  track in 13–16 s. After `playVideo` on the YouTube player, the `<audio>`
  element plays the Dallapé track (duration 4882.5 s). After a seek to
  1:20:50 it keeps advancing in step with real time.
- Pinchtab's browser was unusable for the playback check: its tab reports
  `visibilityState: hidden`, so Chrome never loads media or the YouTube
  player there.

### Cold start

After a 30-minute pause on our side the first page load still took 1.5 s
and got the app directly. The Cockpit logs show why: the first instance
(`…-00001-deployment-…-9svlm`, started 15:01:59 UTC) was still running,
because bots started scanning the new hostname within two minutes of its
certificate being issued (`/.env`, `/.git/HEAD`, `GET /` every few
minutes). Idle gaps of 8 and 13 minutes were not enough for Scaleway to
scale the container to zero. drum-transcribe's logs suggest a new instance
after about 15–20 idle minutes.

Bot requests kept arriving at intervals of 2–10 minutes until at least
16:07 UTC, so an automated 20-minutes-idle check never fired. Antti then
tested a cold start by hand in a browser the same day: the "Starting up…"
page appeared and reloaded into the working app. Cold-start timings were
not measured. To measure them, wait until Cockpit shows no requests for
20 minutes (query `{resource_id="<container id>"}`), then load the page. A
new `resource_instance` name in the logs confirms that the start was cold.

## Block scanner probes with Cloudflare WAF

Keep the `dallape` DNS record proxied. Add an enabled custom rule named
`Dallape: block secret and repository probes` to the `vempai.men` zone's
`http_request_firewall_custom` entry point ruleset, with action `block`:

```json
{
  "description": "Dallape: block secret and repository probes",
  "expression": "(http.host eq \"dallape.vempai.men\") and (starts_with(http.request.uri.path, \"/.env\") or starts_with(http.request.uri.path, \"/.git/\"))",
  "action": "block",
  "enabled": true
}
```

Follow Cloudflare's [custom rule API procedure](https://developers.cloudflare.com/waf/custom-rules/create-api/)
using a token with **Zone WAF Write** permission for `vempai.men`. The Worker
and DNS token described above may need this additional permission.

1. Read `GET /zones/3fa2d208da5e2dfccce10a401b4036fa/rulesets/phases/http_request_firewall_custom/entrypoint`
   under `https://api.cloudflare.com/client/v4`.
2. If the ruleset exists, add the JSON above with
   `POST /zones/<zone_id>/rulesets/<ruleset_id>/rules`. If this named rule
   already exists, update that rule with `PATCH` at the same path plus
   `/<rule_id>` instead of adding a duplicate. Preserve every other rule.
3. Only if the entry point returns 404, create it with
   `POST /zones/<zone_id>/rulesets`, using `name: "Zone custom rules"`,
   `kind: "zone"`, `phase: "http_request_firewall_custom"` and a `rules` array
   containing the JSON above. Stop on authentication or permission errors.
4. Place this rule before any Skip rule that bypasses remaining custom
   rules. Read back the ruleset to verify the expression, action, enabled
   state and order; record its ruleset and rule IDs after deployment.

The [starts_with function](https://developers.cloudflare.com/ruleset-engine/rules-language/functions/#starts_with)
matches `/.env`, `/.env.local`, `/.env.bak`, `/.git/`, `/.git/HEAD` and
`/.git/config`, for any HTTP method and query string. These requests should
stop at Cloudflare before reaching the Worker or waking Scaleway. The host
condition applies to both path prefixes and leaves other zone hostnames
unaffected. `/`, frontend assets and `/api/*` do not match; query strings
containing these probe names do not match on their own.

After deployment, check the blocked paths with:

```bash
for path in /.env /.env.local /.env.bak /.git/ /.git/HEAD /.git/config; do
  curl --path-as-is --silent --show-error --output /dev/null \
    --write-out "$path %{http_code}\n" "https://dallape.vempai.men$path"
done
```

Expect HTTP 403. Confirm the requests match this rule in Cloudflare Security
Events and do not appear in Scaleway request logs; a 403 alone does not prove
WAF blocking. Verify `/`, `/app.js`, `/style.css` and `/api/health` still
return 200 and formats/audio still work. For rollback, disable only this
custom rule, leaving DNS proxying and Worker routes in place.

Deployment pending as of 2026-09-27: this gogo session has no Cloudflare token
in its environment or at the documented local secret-file path. An SSH
attempt to atom failed with `agent refused operation` and `Permission denied`.
The rule is defined here but live WAF blocking has not been verified.

## Earlier attempts

The earlier attempt was blocked at provider deployment: the documented
Scaleway secret file exists and the image builds, but it provides only an access
ID and API key. Scaleway's project API requires an organization UUID; project
discovery returned HTTP 400 (`organization_id` is required/invalid), so no
project, registry namespace, or test service could be created.

The comma retry, Kandev task `44d28237-42c8-47fc-8eff-af059dbd0c92`,
retried task `5f5f0c2e-1492-41fc-bc30-4d7209808ebf` and reproduced the missing
global CLI (`command -v scw` failed). The comma path was available, so
`, scw container namespace list` was attempted.
Comma could not evaluate the Nix derivation because this environment cannot
connect to `/nix/var/nix/daemon-socket/socket` (`Operation not permitted`); it
also could not update its cache under `/home/agent/.local/state/comma` because
that path is read-only. No Scaleway API request or yt-dlp validation from a
Scaleway IP was possible. The command selection below remains usable on a host
where comma can resolve the CLI.
`frontend/config.js` remains unchanged; Cloud Run remains the fallback.

The retry attempt is complete, but deployment and remote validation remain
blocked. The CLI fallback and retry are separate completed tasks in
[TASKS.md](../../TASKS.md); neither establishes that Scaleway deployment succeeded.

## Container assumptions

The container (`deploy/Dockerfile`, formerly `backend/Dockerfile`) is compatible with a serverless container:
it listens on `0.0.0.0`, reads `PORT` with an 8080 fallback, has no persistent
state, and streams `/api/audio` through FastAPI `StreamingResponse`. The image
needs a registry push before deployment. Provider settings to validate when
credentials are available:

- public HTTP endpoint (`Privacy=public`);
- container port 8080, with the platform-injected `PORT` value passed through;
- request-concurrency autoscaling with `min-scale=0` for scale-to-zero and a
  bounded `max-scale` selected for the test;
- request concurrency selected explicitly so long audio streams do not create
  unnecessary instances;
- request timeout at least 900 seconds for long audio streams;
- `ALLOWED_ORIGINS=https://dallape.vempai.men`;
- `YTDLP_COOKIEFILE` only when a separately mounted secret is required.

## CLI invocation

Use the installed CLI when available. On NixOS, fall back to `comma` when
`scw` is not installed:

```bash
if command -v scw >/dev/null 2>&1; then
  SCW=(scw)
elif command -v , >/dev/null 2>&1; then
  SCW=(, scw)
else
  printf '%s\n' 'scw and comma are unavailable' >&2
  exit 1
fi

"${SCW[@]}" container namespace list
```

Use the same `"${SCW[@]}"` prefix for subsequent Scaleway commands. This
preserves direct `scw` execution on hosts where the CLI is installed and
allows NixOS hosts to resolve it through `comma`.

## Checks completed

- `python3 /home/agent/prg/syncop/tools/check_tasks_md.py TASKS.md` passes.
- `podman build -t dallape-backend:scaleway-check backend/` succeeds with the
  existing Dockerfile.
- `UV_CACHE_DIR=/tmp/dallape-uv-cache uv run pytest` starts successfully and
  exercises 22 tests; the sandbox command timed out while the suite was still
  running, so it is not recorded as a completed pass.
- `node --test frontend/tests/providers.test.js` passes (1 test).
- A live yt-dlp request was attempted from the available host and failed before
  contacting YouTube because sandbox DNS is unavailable:
  `Temporary failure in name resolution`. This does not prove access from
  Scaleway IP space.
- The existing unit tests cover the local endpoint's `StreamingResponse` path,
  including ranged reads and streamed chunks. A container-level timing result
  is unavailable because Podman cannot initialize its runtime in this sandbox
  (`/run/user/1002/libpod` is read-only).
- Record cold start as the first request after scale-to-zero and warm latency
  from a second request to `/api/formats`; do not point the frontend at the
  service unless both requests and an audio stream succeed.

The provider assumptions above come from Scaleway's [deployment guide],
[port documentation], [autoscaling reference], and [container limits].

## Follow-up

Done on 2026-09-26; see "Result (2026-09-26)" above. No `frontend/config.js`
change was needed.

[deployment guide]: https://www.scaleway.com/en/docs/serverless-containers/api-cli/deploy-container-cli/
[port documentation]: https://www.scaleway.com/en/docs/serverless-containers/reference-content/port-parameter-variable/
[autoscaling reference]: https://www.scaleway.com/en/docs/serverless-containers/reference-content/containers-autoscaling/
[container limits]: https://www.scaleway.com/en/docs/serverless-containers/reference-content/containers-limitations/
[image-publish procedure]: ../development.md#publish-an-image-after-release-authorization


## Production metadata gap, 2026-11-01

Public users still receive JavaScript that discards backend format metadata,
so available variants can be hidden and labels/download names can use catalog
guesses. This dated recheck adds release evidence and a verification procedure;
it does not fix the deployed service or undo acceptance of the implementation.
Historical deployment results above retain their original dates and scope.

At 2026-11-01 17:33:33 UTC, the agent fetched [the public JavaScript] with
User-Agent `Mozilla/5.0`. Observed HTTP 200, 7,865 bytes, Cloudflare cache status
`HIT`, `Age: 1289`, and `Cache-Control: max-age=14400`. SHA-256:

```text
c90df02bdc7e18a7455def4e9209227bce61c91e3eca1b49f693bd752e95212f
```

The response bytes exactly match [frontend/app.js] at commit `20e6c56`, dated
2026-10-17. This source contains:

```javascript
v.formats = new Set(data.formats.map((f) => f.format_id));
a.download = `${video.title ?? video.id} ${track.fmt.abr} kbps.${track.fmt.ext}`;
```

The latter is the filename assignment within the completed-track branch. The
old client retains only IDs and uses fixed-catalog bitrate/container metadata.
Local main at `e2b0ed6` includes accepted implementation `bade6f2`, retains a map
of backend entries and uses the backend filename. Its app.js SHA-256 is
`3c4a24c470c486834700d44acdc5bd30751855f3feece7ed30cb8680516e2408`.
The conclusion rests on byte identity and these behaviors, not merely unequal
hashes. The cache hit does not establish whether the origin image is old or
only the cached asset is old. No origin, live format extraction or audio request
was made in this follow-up.

The agent reran four frontend metadata tests and ten backend contract cases;
all passed, with one existing Starlette/AnyIO deprecation warning. Production
metadata agreement remains unverified. The accepted metadata issue stays
accepted; the [release-gate task] owns the next release check. The
[reproducible-image task] and [public-service policy task] remain unstarted.

### Metadata check after an authorized release

Owner: Antti, the next authorized Scaleway release operator. Run only after a
separately authorized container release containing the metadata change and its
compatible backend. Record the full release commit and image digest first.
These checks read the service; they do not build, push, restart, purge caches or
change credentials. Audio selection still consumes normal extraction/transfer
resources, so perform it only within that release's verification authorization.
No action is requested before that event.

1. From the repository root at the exact released commit, with Python 3.12+
   and network access, run this public-source comparison. A browser cache
   bypass or query-string URL alone does not prove the ordinary public URL is
   current. This checks the ordinary public URL and retains its response in
   memory without changing the repository:

   ```bash
   export RELEASE_COMMIT="$(git rev-parse HEAD)"
   python3 - <<'PY_CHECK'
   import hashlib
   import os
   import subprocess
   import urllib.request
   from datetime import datetime, UTC

   revision = os.environ["RELEASE_COMMIT"]
   subprocess.run(["git", "merge-base", "--is-ancestor", "bade6f2", revision], check=True)
   expected = subprocess.check_output(["git", "show", f"{revision}:frontend/app.js"])
   request = urllib.request.Request(
       "https://dallape.vempai.men/app.js", headers={"User-Agent": "Mozilla/5.0"}
   )
   with urllib.request.urlopen(request, timeout=40) as response:
       actual = response.read()
       print(datetime.now(UTC).isoformat(), "HTTP", response.status)
       for key in ("CF-Cache-Status", "Age", "Cache-Control", "ETag"):
           print(key, response.headers.get(key))
   print("release", revision)
   print("public", len(actual), hashlib.sha256(actual).hexdigest())
   print("candidate", len(expected), hashlib.sha256(expected).hexdigest())
   print("PASS: released source served" if actual == expected else "FAIL: public source differs")
   raise SystemExit(0 if actual == expected else 1)
   PY_CHECK
   ```

   Save the output here. A mismatch fails the source gate and requires the
   release owner to distinguish stale Cloudflare content from an old origin
   image under separate authorization. Do not infer that a deploy or cache
   purge succeeded from its command exit status alone.

2. Open [the public application] in a fresh browser tab, open Developer Tools
   Network with Preserve log enabled, and preview a short YouTube video. Click
   a format to trigger the real `/api/formats` request. Save its status and
   JSON response for this video, without signed upstream URLs or credentials.
   Confirm the loaded app.js is the candidate checked in step 1. An extraction
   error is a failed/unverified API gate, not evidence of missing formats.

3. Use a returned known catalog ID, such as `140` or `251`, when available.
   Compare that column's codec, extension and bitrate with the exact response
   entry. A changed bitrate must replace the initial estimated catalog value.
   After clean transfer completion, inspect the Download link's `download`
   attribute and the audio response's decoded `Content-Disposition` filename.
   Both must equal the selected entry's `filename`, including extension. The
   `/api/audio` request's `format` parameter must equal its `format_id`, and
   Content-Type must agree with the selected MIME container. Browser decoding
   failure may leave the file download-only; it must not relabel it unavailable.

4. Repeat with a real response containing unknown/language-variant IDs. The
   captured multilingual sample used `TJ2ifmkGGus`; availability can change.
   Preserve the exact suffixes, such as `139-23`, without stripping or merging
   them. Each response ID must have a separate selectable column. Compare
   language, variant note, codec, bitrate and extension with that exact entry,
   and inspect its audio request and completed Download name as in step 3.
   Never infer language from ID or bitrate. Save the selected IDs and observed
   values, not a claim that the whole multilingual catalog was exercised.

5. If a live entry lacks bitrate or size, confirm `Unknown bitrate` or
   `Unknown size` before fetching, with no catalog substitute. Approximate size
   must say `Estimated`; after completion the measured byte size replaces it.
   An absent language must not acquire a language label. If the provider offers
   no such entry, record that live edge case as unexercised and run the local
   missing-field fixture check below. A local pass must be reported separately,
   not as a live missing-field observation. Use the same rule if no suitable
   known ID or multilingual variant is available: the corresponding live gate
   remains unverified and requires a suitable sample before it can pass.

6. Save UTC time, browser/version, release commit, image digest, video/format
   IDs, sanitized format JSON, a screenshot of selected labels, request IDs,
   response MIME, link filename and each pass/fail/unexercised result here.
   Missing candidate source, substituted labels, merged IDs, wrong filename or
   guessed missing values fail this metadata gate. Record extraction failures
   separately from browser decoding limitations. Resume the [release-gate task]
   with these observations; do not mark the whole release verified from this
   metadata check alone.

The agent executed the source-check block above against local release candidate
`e2b0ed6` at 2026-11-01 17:34:55 UTC. It returned exit code 1 and
`FAIL: public source differs`, as expected for the observed stale public file.
The candidate was 22,264 bytes; public remained 7,865 bytes with the same hash
recorded above. This checks the procedure's real failure path, not a simulated
response. Its success path and live backend/browser agreement await the next
authorized release.

The existing local regression commands, from the repository root, are:

```bash
node --test --test-name-pattern='authoritative known-ID|captured variants|missing metadata|no supported formats' frontend/tests/app.test.js
(cd backend && uv run --frozen pytest -q tests/test_app.py -k 'captured_multilingual or missing_bitrate or format_allowlist or download_filename or audio_formats_filter')
python3 tools/check_tasks_md.py TASKS.md
```

The release-gate owner records a live missing-field case as unexercised when
only the fixture check can cover it; that limitation must remain visible in the
release evidence. No application-release hook exists in the repository or the
T3 project scheduler as checked on 2026-11-01. No hook, recurring job or automatic
wake-up was created. Antti runs this gate at the next authorized release and
records its outcome here; an OS rebuild is not its trigger.

[the public JavaScript]: https://dallape.vempai.men/app.js
[the public application]: https://dallape.vempai.men/
[frontend/app.js]: ../../frontend/app.js
[release-gate task]: 11-document-actual-contracts-and-finish-the-existing-release-gate.md
[reproducible-image task]: 7-verify-a-reproducible-youtube-capable-release-image.md
[public-service policy task]: 8-bound-public-audio-work-and-decide-safe-cookie-policy.md
