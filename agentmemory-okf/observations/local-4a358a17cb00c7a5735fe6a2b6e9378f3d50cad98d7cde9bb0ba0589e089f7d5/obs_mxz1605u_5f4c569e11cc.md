---
type: CommandRun
title: YouTube Music playlist download attempted with yt-dlp
description: 35 archive entries recorded, but yt-dlp exited with code 1
resource: agentmemory://observation/obs_mxz1605u_5f4c569e11cc
tags: ["yt-dlp", "YouTube Music playlist download", "mp3 conversion", "download archive", "commandrun"]
timestamp: 2026-12-22T18:21:43.122427+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 4
confidence: 1
---
# Summary

A playlist download was attempted into /tmp/pltest2 with mp3 output. The tool reported success at the shell level, but yt-dlp itself exited with code 1 and recorded 35 archive entries. This matters because the download may be incomplete or failed despite the clean tool status.

## Facts
- Command used /home/davec/.local/bin/download_playlist.sh to download YouTube Music playlist https://music.youtube.com/playlist?list=PL7geoeWeH7nRFVskaMzqRkk-6liswEVkD into /tmp/pltest2 as mp3.
- yt-dlp version was 2026.12.12 at /home/davec/.local/bin/yt-dlp.
- yt-dlp reported exit code 1, while the terminal command overall returned exit code 0 after piping through tail.
- Archive file /tmp/pltest2/.archive.txt had 35 entries.
- Log file was /home/davec/.hermes/cache/scratch/ytdlp_playlist.Vqh5AI.log.

## Concepts
- yt-dlp
- YouTube Music playlist download
- mp3 conversion
- download archive

## Files
- `/tmp/pltest2`
- `/tmp/pltest2/.archive.txt`
- `/home/davec/.local/bin/download_playlist.sh`
- `/home/davec/.local/bin/yt-dlp`
- `/home/davec/.hermes/cache/scratch/ytdlp_playlist.Vqh5AI.log`

_Importance: 4 · Confidence: 1_
