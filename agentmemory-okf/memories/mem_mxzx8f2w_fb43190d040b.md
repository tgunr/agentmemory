---
type: Fact
title: # Download YouTube music playlist to /Volumes/alpha/media/newmusic #2

source: h
description: # Download YouTube music playlist to /Volumes/alpha/media/newmusic #2

source: hermes
session_id: local-31084c560f6dcb05271b2465ccd536582847f1aeca7bf93c14fe6361a3c4c9d8
resource: hermes://session/loca
resource: agentmemory://memory/mem_mxzx8f2w_fb43190d040b
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/projects/Develop"]
timestamp: 2026-12-23T09:19:59.841Z
source: agentmemory
strength: 7
---
# Content

# Download YouTube music playlist to /Volumes/alpha/media/newmusic #2

source: hermes
session_id: local-31084c560f6dcb05271b2465ccd536582847f1aeca7bf93c14fe6361a3c4c9d8
resource: hermes://session/local-31084c560f6dcb05271b2465ccd536582847f1aeca7bf93c14fe6361a3c4c9d8

# Conversation

- **Session ID:** `local-31084c560f6dcb05271b2465ccd536582847f1aeca7bf93c14fe6361a3c4c9d8`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.5
- **Started:** 2026-12-22T11:15:38Z
- **Ended:** 2026-12-22T11:47:45Z
- **Messages:** 56
- **CWD:** `/Users/davec/projects/Develop`
- **Tokens:** 47784 in / 6663 out
- **Est. cost:** $0.0091

---

### 👤 User — 2026-12-22T11:16:16Z

# Kanban task t_e558747b: Download YouTube music playlist to /Volumes/alpha/media/newmusic

Assignee: default
Status:   running
Workspace: dir @ /Users/davec/projects/Develop

## Body
Goal: download every track from a YouTube music playlist URL to /Volumes/alpha/media/newmusic as full-length audio files.

Context: the playlist URL may be supplied separately or missing from this brief. If no URL is available, stop and report that you need the playlist URL rather than guessing.

Approach:
1. Check the target volume exists and is writable (mkdir -p /Volumes/alpha/media/newmusic). If /Volumes/alpha is not mounted, report that instead of writing elsewhere.
2. Ensure tooling: yt-dlp (install/upgrade via brew or pipx) and ffmpeg (needed for audio extraction). Prefer the latest yt-dlp, since YouTube changes break old versions.
3. Download with audio extraction, e.g. yt-dlp -x --audio-format mp3 --audio-quality 0 -o '/Volumes/alpha/media/newmusic/%(playlist_title)s/%(playlist_index)02d - %(title)s.%(ext)s' --download-archive /Volumes/alpha/media/newmusic/.archive.txt '<PLAYLIST_URL>'. Use --ignore-errors so one bad track does not abort the playlist.
4. If blocked (403, 'sign in to confirm you're not a bot', 429, DRM errors), research and try in order: --cookies-from-browser with an available browser profile, exported cookies.txt, alternate player clients (--extractor-args 'youtube:player_client=...'), rate limiting (--sleep-requests, --limit-rate), and retry flags. Document what you tried in your final report.
5. Verify success with ffprobe on at least one downloaded file: confirm it is audio, non-trivial size, and its duration is within a few seconds of the expected track duration (i.e. a full-length music file, not a fragment). Re-run yt-dlp if any file looks truncated.

Acceptance criteria: at least one verified full-length music file exists in /Volumes/alpha/media/newmusic, the playlist was processed to completion or failures were itemized, and the final report lists file count, any failed tracks with reasons, and the workarounds used.

## Prior attempts on this task
### Attempt 1 — spawn_failed (default, 2026-12-22 03:51, 1h ago)
_error_: workspace: [Errno 13] Permission denied: '/Users/davec/projects'
_metadata_: `{"failures": 1, "retry_status": "ready"}`

### Attempt 2 — blocked (default, 2026-12-22 04:58, 17m ago)
workspace permission error fixed: /Users/davec/projects now resolves to /Volumes/projects; clearing failure stamp to retry

### Attempt 3 — blocked (default, 2026-12-22 04:59, 16m ago)
Need: Paste the YouTube playlist URL to download (e.g. https://music.youtube.com/playlist?list=...).
Why: The task body, comments, attachments, env, and workspace contain no playlist URL, and guessing would be wrong.
How to reply: Paste the playlist URL in a reply here.
Subject: YouTube music playlist download
Next step: Download all tracks with yt-dlp audio extraction into /Volumes/alpha/media/newmusic and verify with ffprobe.
Prepared: /Volumes/alpha/media/newmusic is mounted and writable; yt-dlp 2026.12.12 and ffmpeg/ffprobe are installed and ready.

## Comment thread
comment from worker `auto-decomposer` at 2026-12-22 03:51, 1h ago:
Specified — updated title, body and promoted to todo.

comment from worker `default` at 2026-12-22 04:58, 17m ago:
BLOCKED: workspace permission error fixed: /Users/davec/projects now resolves to /Volumes/projects; clearing failure stamp to retry

comment from worker `default` at 2026-12-22 04:58, 16m ago:
UNBLOCK: workspace /Users/davec/projects restored as symlink to /Volumes/projects; retrying after Permiss
