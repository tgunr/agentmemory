---
type: CommandRun
title: yt-dlp playlist download failed with exit code 1
description: Terminal execution of download_playlist.sh targeting YouTube Music URL
resource: agentmemory://observation/obs_mxz1uc6q_c3db7d114f71
tags: ["yt-dlp", "YouTube Music download", "playlist archiving", "command exit codes", "commandrun"]
timestamp: 2026-12-22T18:40:38.450678+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 4
confidence: 1
---
# Summary

A playlist download script was executed for a YouTube Music URL, saving MP3 output to /tmp/pltest5. Although the terminal command returned exit code 0, yt-dlp itself failed with exit code 1 and reported one non-unavailable error, yielding SCRIPT_RC=1 and zero archived entries.

## Facts
- Command: mkdir -p /tmp/pltest5; /home/davec/.local/bin/download_playlist.sh "https://music.youtube.com/watch?v=xxxxxxxxxxx" /tmp/pltest5 mp3; echo "SCRIPT_RC=$?"
- yt-dlp version 2026.12.12 at /home/davec/.local/bin/yt-dlp
- yt-dlp exit code: 1; Other errors: 1; Archive entries: 0 (new this run: 0)
- SCRIPT_RC=1 despite terminal exit_code 0
- Log file: /home/davec/.hermes/cache/scratch/ytdlp_playlist.pYhkbc.log
- Duration: 2383ms; output directory /tmp/pltest5; format mp3

## Concepts
- yt-dlp
- YouTube Music download
- playlist archiving
- command exit codes

## Files
- `/home/davec/.local/bin/download_playlist.sh`
- `/home/davec/.local/bin/yt-dlp`
- `/tmp/pltest5`
- `/tmp/pltest5/.archive.txt`
- `/home/davec/.hermes/cache/scratch/ytdlp_playlist.pYhkbc.log`

_Importance: 4 · Confidence: 1_
