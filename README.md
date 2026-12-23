# Dallapé – audio format comparison and download

> This is a prototype developed using AI coding agents and not intended for production use.

Dallapé compares and downloads YouTube audio tracks in the browser.
It runs on your own computer; the [development guide] shows how to start it.
Its public site, dallape.vempai.men, was retired on 2026-12-23.

Enter a supported YouTube URL or an 11-character video ID and select **Preview**.
Click an audio format to fetch it; the first click also checks which formats are
available for that video. The original sound continues until the selected track
can play. A completed file gets a **Download** link, even if the browser cannot
decode it. The ring shows download progress and the dot shows playback position.

Audio is cached in the current tab within configurable video and byte limits.
Reloading clears it. See [audio behavior and API] for supported inputs, metadata,
playback recovery, cache settings and the HTTP contract.

## Development

The [development guide] covers local startup, tests, configuration and the
retired cloud deployment. The application uses static JavaScript
and a Python backend; both are served from one origin by default.

Current work and acceptance state live in [TASKS.md]. The [architecture recheck]
and [documentation review] distinguish implemented behavior from remaining
release and operating-policy work. Dated reviews describe their own snapshots.

[audio behavior and API]: docs/audio-contract.md
[development guide]: docs/development.md
[TASKS.md]: TASKS.md
[architecture recheck]: docs/reviews/2026-10-21-architecture-recheck.md
[documentation review]: docs/reviews/2026-10-22-docs-review.md
