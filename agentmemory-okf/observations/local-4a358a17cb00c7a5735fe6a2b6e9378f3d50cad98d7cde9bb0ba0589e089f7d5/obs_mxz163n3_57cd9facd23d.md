---
type: CommandRun
title: yt-dlp playlist log check: 10 unavailable videos, 35 mp3s
description: Diagnosing a yt-dlp download log for a Three Dog Night playlist
resource: agentmemory://observation/obs_mxz163n3_57cd9facd23d
tags: ["yt-dlp", "YouTube Music playlist", "video unavailable errors", "archive duplicate skipping", "mp3 download", "commandrun"]
timestamp: 2026-12-22T18:21:47.631927+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 1
confidence: 1
---
# Summary

A terminal check was run against a yt-dlp log for a Three Dog Night hits playlist. The log shows 10 unavailable videos (expected partial failures) and 3 previously archived skips, while /tmp/pltest2 holds 35 downloaded mp3s, indicating the download mostly succeeded.

## Facts
- 10 videos in the log errored with "Video unavailable. This video is not available" (IDs: ieXn7Tb7IoA, UePCDkouNf8, k2ANB6oh09Y, PEy6968xO-I, TjmOGtTBU78, qRO7Kh2SD30, 9nraC4mRlzY, qQveXNnbkN8, utFb4VbTMvY, --LeQjpyHp8)
- Warning: YouTube Music is not directly supported; redirected to https://www.youtube.com/playlist?list=PL7geoeWeH7nRFVskaMzqRkk-6liswEVkD
- Log reports "10 unavailable videos are hidden"
- 3 entries matched "has already been recorded in the archive" (skipped as duplicates)
- /tmp/pltest2 contains playlist directory "Three Dog Night： The Best And The Greatest Hits" with 35 .mp3 files

## Concepts
- yt-dlp
- YouTube Music playlist
- video unavailable errors
- archive duplicate skipping
- mp3 download

## Files
- `/home/davec/.hermes/cache/scratch/ytdlp_playlist.Vqh5AI.log`
- `/tmp/pltest2`

_Importance: 1 · Confidence: 1_
