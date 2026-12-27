---
type: task
title: Downloaded 118-track YouTube Music playlist as MP3s
description: YouTube Music playlist "Top songs" archived via yt-dlp and ffprobe-verified
resource: agentmemory://observation/obs_mxymwiak_0e9a43f06a47
tags: ["yt-dlp", "ffprobe verification", "YouTube Music playlist download", "MP3 audio extraction", "download archive", "task"]
timestamp: 2026-12-22T11:42:25.436344+00:00
source: agentmemory
session_id: local-31084c560f6dcb05271b2465ccd536582847f1aeca7bf93c14fe6361a3c4c9d8
importance: 5
confidence: 1
---
# Summary

A YouTube Music playlist with 118 tracks was fully downloaded as MP3s using yt-dlp and verified with ffprobe. The 848 MB of audio was saved to the target directory with a download archive to prevent duplicates; an initial simulate-only run was corrected with --no-simulate, and no anti-bot workarounds were required.

## Facts
- 118 tracks downloaded from YouTube Music playlist "Top songs" (https://music.youtube.com/playlist?list=OLAK5uy_mXzjpnNAyJgeZeTE6brW7QM13NfUzm0vU)
- Saved to /Volumes/alpha/media/newmusic/Top songs as full-length MP3s, 848 MB total
- All 118 files verified with ffprobe: codec_name=mp3, codec_type=audio, max duration delta vs expected 0.96s, 0 failures
- Download archive maintained at /Volumes/alpha/media/newmusic/.archive.txt
- yt-dlp 2026.12.12 with ffmpeg/ffprobe /usr/bin; no bot-check or 403 workarounds needed
- Initial --print attempt implied --simulate and skipped downloading; fixed by adding --no-simulate
- Task marked complete via kanban_complete (task_id t_e558747b, run_id 4)

## Concepts
- yt-dlp
- ffprobe verification
- YouTube Music playlist download
- MP3 audio extraction
- download archive

## Files
- `/Volumes/alpha/media/newmusic/Top songs`
- `/Volumes/alpha/media/newmusic/.archive.txt`

_Importance: 5 · Confidence: 1_
