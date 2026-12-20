# Restore YouTube video fetching from the cloud container

Added on 2026-12-20 at Antti's request, after a Drumless song failed.
Drumless is the drum-transcribe cloud site, which gets YouTube sound through Dallapé.
This is a proposal: no fix is chosen or authorized yet.

## Problem

YouTube refuses the public Dallapé service's video lookups.
`/api/formats` answers 502 for every video, so no format list and no audio can be fetched.
The container log shows yt-dlp's reason each time: "Sign in to confirm you're not a bot."

Who is affected:

- Dallapé's own page cannot list a video's audio formats.
- Drumless cannot make a song from any YouTube link or search result.
  Its visitors see "YouTube did not hand over this video's sound (HTTP Error 502: Bad Gateway)".

`/api/health` and `/api/search` still work.

## Evidence from 2026-12-20

- All 11 `/api/formats` requests between 16:02 and 21:02 UTC were refused.
- At least two videos were refused. Drumless had fetched one of them successfully on 2026-12-08.
- That fetch, at 02:15 UTC, is the last successful one known.
- The container logs reach back only to 2026-12-14, so the exact start is unknown.
- From tinni, yt-dlp 2026.8.19 and 2026.12.12 both read the same video without cookies.
  The locked yt-dlp version alone therefore does not explain the refusal.
- [The lookup code] turns every yt-dlp `DownloadError` into the same 502, so callers cannot see the reason.

## Not checked

- Whether the live container sets `YTDLP_COOKIEFILE`.
- Whether the refusal follows the container's outgoing network address.
- Whether the image's challenge-runtime setup plays a part. [The release-image task] covers that setup.
- Whether the refusal passes by itself.

## Candidate approaches

None is examined or chosen.

- Redeploy or wait, in case another outgoing address is accepted.
- Follow yt-dlp's own guidance for this refusal, starting from the links in its error message.
- Use account cookies. [The cookie-policy task] owns that decision and its isolation work.
- Fetch through a network YouTube accepts, such as tinni's, at the cost of depending on that machine.

## Acceptance criteria

- The public service's `/api/formats` and `/api/audio` succeed for representative videos, after a cold and a warm start.
- Drumless makes a song from a YouTube link again.
- The record states the cause found, the approach chosen and the date of the checks.
- No cookie or credential is baked into an image, as [the development guide] requires.
- Any use of account authority follows the decision in [the cookie-policy task].

[The lookup code]: ../../backend/app.py
[The release-image task]: 7-verify-a-reproducible-youtube-capable-release-image.md
[The cookie-policy task]: 8-bound-public-audio-work-and-decide-safe-cookie-policy.md
[the development guide]: ../development.md
