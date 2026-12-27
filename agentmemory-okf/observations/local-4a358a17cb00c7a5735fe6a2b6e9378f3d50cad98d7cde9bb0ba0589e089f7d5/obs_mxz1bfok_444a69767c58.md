---
type: CommandRun
title: Terminal log: YouTube playlist audio download setup
description: yt-dlp and ffmpeg are ready; playlist extraction started with warnings
resource: agentmemory://observation/obs_mxz1bfok_444a69767c58
tags: ["yt-dlp", "ffmpeg", "ffprobe", "YouTube Music playlist", "audio extraction", "download archive", "commandrun"]
timestamp: 2026-12-22T18:25:56.516993+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 5
confidence: 1
---
# Summary

The inspected log records preparation and the initial yt-dlp invocation for downloading the YouTube playlist as MP3 files. It confirms tooling and target readiness and shows warnings about YouTube Music redirection and a missing JavaScript runtime, but the captured output does not show final download completion or ffprobe verification results.

## Facts
- Inspected terminal log /home/davec/.hermes/cache/terminal-output/out-1797944776-2976847-f950.log (31796 bytes).
- Target directory /Volumes/alpha/media/newmusic is mounted and writable.
- yt-dlp was upgraded to 2026.12.12 via uv tool install --force; the old /home/davec/.local/bin/yt-dlp shim was broken by ModuleNotFoundError: No module named 'yt_dlp'.
- ffmpeg and ffprobe are installed and ready for audio extraction and verification.
- Playlist source is https://music.youtube.com/playlist?list=OLAK5uy_mXzjpnNAyJgeZeTE6brW7QM13NfUzm0vU, redirected by yt-dlp to https://www.youtube.com/playlist?list=OLAK5uy_mXzjpnNAyJgeZeTE6brW7QM13NfUzm0vU.
- Download command uses yt-dlp -x --audio-format mp3 --audio-quality 0 --ignore-errors with output template under /Volumes/alpha/media/newmusic and archive /Volumes/alpha/media/newmusic/.archive.txt.
- Warnings include YouTube Music not being directly supported and no supported JavaScript runtime found, with only deno enabled by default.
- The captured log output is truncated before a final completion or verification status.

## Concepts
- yt-dlp
- ffmpeg
- ffprobe
- YouTube Music playlist
- audio extraction
- download archive

## Files
- `/home/davec/.hermes/cache/terminal-output/out-1797944776-2976847-f950.log`
- `/Volumes/alpha/media/newmusic/.archive.txt`

_Importance: 5 · Confidence: 1_
