---
type: CommandRun
title: YouTube Music playlist downloaded as MP3 via yt-dlp
description: Ran download_playlist.sh on PL7geoeWeH7nRFVskaMzqRkk-6liswEVkD; 35 new tracks archived
resource: agentmemory://observation/obs_mxz23cb0_26aa0882fa5a
tags: ["yt-dlp", "playlist archive management", "audio extraction", "shell script automation", "commandrun"]
timestamp: 2026-12-22T18:47:38.508402+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 5
confidence: 1
---
# Summary

A terminal command executed download_playlist.sh against a YouTube Music playlist URL using yt-dlp. The script downloaded 35 new tracks as MP3 into /Volumes/alpha/media/newmusic, skipping 3 already archived and 10 unavailable items. Despite yt-dlp returning exit code 1, the wrapper script exited 0, indicating graceful handling of partial failures. The archive now contains 179 entries.

## Facts
- Command: /home/davec/.local/bin/download_playlist.sh "https://music.youtube.com/playlist?list=PL7geoeWeH7nRFVskaMzqRkk-6liswEVkD"
- Tool: terminal, duration: 375064 ms, exit code: 0
- yt-dlp version: 2026.12.12 at /home/davec/.local/bin/yt-dlp
- Output directory: /Volumes/alpha/media/newmusic, format: mp3
- Archive file: /Volumes/alpha/media/newmusic/.archive.txt (144 entries before run)
- Archive entries after run: 179 (35 new this run, 3 already archived)
- Unavailable/skipped: 10 tracks, other errors: 0
- Log file: /home/davec/.hermes/cache/scratch/ytdlp_playlist.0Dug9d.log
- yt-dlp exit code: 1, script exit code (SCRIPT_RC): 0

## Concepts
- yt-dlp
- playlist archive management
- audio extraction
- shell script automation

## Files
- `/home/davec/.local/bin/download_playlist.sh`
- `/home/davec/.local/bin/yt-dlp`
- `/Volumes/alpha/media/newmusic`
- `/Volumes/alpha/media/newmusic/.archive.txt`
- `/home/davec/.hermes/cache/scratch/ytdlp_playlist.0Dug9d.log`

_Importance: 5 · Confidence: 1_
