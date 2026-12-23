# Development

## Local development

Use uv and Python 3.12 or newer, as declared in [backend/pyproject.toml]. The
2026-10-22 documentation check ran the locked dependencies with Python 3.14.7
and Node v24.21.0. No frontend dependency install is needed for the unit tests.

From the repository root, run the backend tests in a subshell:

```sh
(cd backend && uv run --frozen pytest)
```

Run the frontend tests and required tracker check from the repository root:

```sh
node --test frontend/tests/*.test.js
python3 tools/check_tasks_md.py TASKS.md
```

Start the development server in its own terminal, from the repository root:

```sh
cd backend
uv run --frozen uvicorn app:app --reload
```

Open [the local application]. The backend serves [frontend/] and the API from
one origin. [Audio behavior and API] describes the endpoint and playback contract.
The tracker checker detects matching normalized bullet text across headings; it
does not validate issue identity, dependencies or every rule in [TASKS.md].

The optional [tools/check_audio_browser.mjs] exercises locally generated
AAC/Opus and invalid media with a fake YouTube player. It requires external
Playwright, Chromium and ffmpeg, and runs from the repository root:

```sh
node tools/check_audio_browser.mjs
```

`PLAYWRIGHT_MODULE` can select the installed Playwright module, and
`CHROMIUM_EXECUTABLE_PATH` can select the browser executable. The script checks
real decoding, fallback, keyboard state and retention; it does not establish
live YouTube playback or progressive network delivery. Its audio routes release
complete response bodies. Historical results are in the [architecture recheck].

## Configuration

[frontend/config.js] sets `DALLAPE_API_BASE` to an empty string for same-origin
requests. Its audio retention settings are documented once under [cache settings].
Reload the page after changing frontend configuration.

[backend/app.py] reads these optional environment variables:

- **ALLOWED_ORIGINS:** comma-separated CORS origins, default `*`. Values are
  split literally, so omit surrounding spaces. CORS is browser access policy;
  it does not authenticate callers or limit extraction/transfer work.
- **YTDLP_COOKIEFILE:** unset by default; a Netscape cookie-file path passed
  directly to every extraction and stream operation. The locked yt-dlp can save
  this file on close, so a read-only mount is not supported safely and concurrent
  operations can share writes. Public callers also share the account's access.
  The [public-service and cookie-policy task] owns the unresolved policy and
  isolation work. Never bake cookies or credentials into an image.

The application keeps no media files or durable data. `ydl_opts` leaves yt-dlp's
filesystem cache enabled, and cookie mode can write the configured file. There
is no application admission cap or media size/duration policy. The [stream
contract] describes the existing timeouts and their limits. A search is
bounded only by its fixed six results and 100-character words.

## Local container

[deploy/Dockerfile] builds one image from the repository root and serves
[frontend/] and `/api/*` together. It installs frozen production dependencies
and defaults `PORT` to 8080; the entry command reads `PORT`. The development
server above needs no image.

To update yt-dlp, run `uv lock --upgrade-package yt-dlp` from [backend/], then
validate the candidate image and provider behavior before using it. The
current image uses a mutable base tag and the locked bare yt-dlp package;
challenge-runtime reproducibility is part of the [release-image task].

## Retired cloud deployment

Antti retired the public site on 2026-12-23. YouTube refused the cloud
container's requests, and Antti chose not to keep working around that.
Running Dallapé on a local computer remains supported.

Removed on 2026-12-23:

- the Cloudflare Worker `dallape-front` and its two routes
- the DNS record for `dallape.vempai.men`
- the Scaleway image store (registry namespace) `dallape`

Removed on 2026-12-24:

- the Scaleway container `app` and its containers namespace `dallape`

Not removed by these steps, and not checked since: the Cloudflare firewall
rule "Dallape: block secret and repository probes". It matches only the
retired address, so it does nothing now.

The Scaleway **project** is also named `dallape`. It holds drum-transcribe's
containers, images and buckets, so it must stay.

The old release procedure is in this file's history:
`git show 48bfca7e653534d19410095dda661fa8b8469a99:docs/development.md`. The Worker's
source is there too, under `deploy/cloudflare/`.

[backend/pyproject.toml]: ../backend/pyproject.toml
[the local application]: http://localhost:8000/
[frontend/]: ../frontend/
[backend/]: ../backend/
[Audio behavior and API]: audio-contract.md
[TASKS.md]: ../TASKS.md
[tools/check_audio_browser.mjs]: ../tools/check_audio_browser.mjs
[architecture recheck]: reviews/2026-10-21-architecture-recheck.md
[frontend/config.js]: ../frontend/config.js
[backend/app.py]: ../backend/app.py
[cache settings]: audio-contract.md#cache-settings
[stream contract]: audio-contract.md#http-contract
[deploy/Dockerfile]: ../deploy/Dockerfile
[release-image task]: tasks/7-verify-a-reproducible-youtube-capable-release-image.md
[public-service and cookie-policy task]: tasks/8-bound-public-audio-work-and-decide-safe-cookie-policy.md

Retired task sources (1, 17): `git show d63d8d4817548d9d9344464eb42be2649ee21f20:TASKS.md`.
