---
type: CommandRun
title: download_playlist.sh tested on YouTube Music playlist
description: Terminal command execution with yt-dlp, archive check, and syntax validation
resource: agentmemory://observation/obs_mxz1tvhc_1859bd057391
tags: ["yt-dlp playlist download", "download_playlist.sh", "shell script testing", "archive-based deduplication", "commandrun"]
timestamp: 2026-12-22T18:40:16.800219+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 5
confidence: 1
---
# Summary

A shell script for downloading YouTube Music playlists was syntax-checked and executed against a test playlist. The run completed with no new downloads because all 38 tracks were either already archived or unavailable, resulting in exit code 0 despite yt-dlp reporting exit code 1 internally.

## Facts
- Command ran chmod +x, bash -n syntax check (SYNTAX_OK), then executed /home/davec/.local/bin/download_playlist.sh
- Target URL: https://music.youtube.com/playlist?list=PL7geoeWeH7nRFVskaMzqRkk-6liswEVkD
- Output dir: /tmp/pltest3, format: mp3, archive: /tmp/pltest3/.archive.txt with 35 entries
- yt-dlp exit code: 1, new this run: 0, already archived: 38, unavailable/skipped: 10, other errors: 0
- Script overall return code: 0, status: ok, duration: 33681ms
- Log written to /home/davec/.hermes/cache/scratch/ytdlp_playlist.y31BWI.log
- Command was flagged for delete in root path and auto-approved by smart approval

## Concepts
- yt-dlp playlist download
- download_playlist.sh
- shell script testing
- archive-based deduplication

## Files
- `/home/davec/.local/bin/download_playlist.sh`
- `/tmp/pltest3/.archive.txt`
- `/home/davec/.hermes/cache/scratch/ytdlp_playlist.y31BWI.log`

_Importance: 5 · Confidence: 1_
