---
type: Fact
title: # Download YouTube music playlist to /Volumes/alpha/media/newmusic

source: herm
description: # Download YouTube music playlist to /Volumes/alpha/media/newmusic

source: hermes
session_id: local-73b76c99d99ad4b367c1327167af798472b9a147be82497b505a55924fd13e36
resource: hermes://session/local-7
resource: agentmemory://memory/mem_mxzx99k8_2aaded4695dd
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/projects/Develop"]
timestamp: 2026-12-23T09:19:59.841Z
source: agentmemory
strength: 7
---
# Content

# Download YouTube music playlist to /Volumes/alpha/media/newmusic

source: hermes
session_id: local-73b76c99d99ad4b367c1327167af798472b9a147be82497b505a55924fd13e36
resource: hermes://session/local-73b76c99d99ad4b367c1327167af798472b9a147be82497b505a55924fd13e36

# Conversation

- **Session ID:** `local-73b76c99d99ad4b367c1327167af798472b9a147be82497b505a55924fd13e36`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.5
- **Started:** 2026-12-22T10:59:29Z
- **Ended:** 2026-12-22T11:13:24Z
- **Messages:** 49
- **CWD:** `/Users/davec/projects/Develop`
- **Tokens:** 50160 in / 5178 out
- **Est. cost:** $0.0083

---

### 👤 User — 2026-12-22T11:00:30Z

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

### Attempt 2 — blocked (default, 2026-12-22 04:58, 1m ago)
workspace permission error fixed: /Users/davec/projects now resolves to /Volumes/projects; clearing failure stamp to retry

## Comment thread
comment from worker `auto-decomposer` at 2026-12-22 03:51, 1h ago:
Specified — updated title, body and promoted to todo.

comment from worker `default` at 2026-12-22 04:58, 1m ago:
BLOCKED: workspace permission error fixed: /Users/davec/projects now resolves to /Volumes/projects; clearing failure stamp to retry

comment from worker `default` at 2026-12-22 04:58, just now:
UNBLOCK: workspace /Users/davec/projects restored as symlink to /Volumes/projects; retrying after Permission denied


work kanban task t_e558747b

### 🤖 Assistant — 2026-12-22T11:00:37Z

**Tool call: kanban_show**

```json
{}
```

### 🤖 Assistant — 2026-12-22T11:00:42Z

**Tool call: kanban_attachments**

```json
{}
```

**Tool call: terminal**

```json
{
  "command": "pwd; ls -la /Users/davec/projects/Develop 2>&1 | head -50; echo ---; env | grep -i -E 'kanban|playlist|youtube' ; echo ---; ls -la /Volumes/alpha/media/newmusic 2>&1 | head"
}
```

### 🤖 Assistant — 2026-12-22T11:00:52Z

**Tool call: terminal**

```json
{
  "command": "cd /home/davec/.hermes/kanban/boards/develop && sqlite3 kanban.db \".tables\" 2>&1; ec
