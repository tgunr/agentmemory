---
type: CommandRun
title: yt-dlp playlist processing completed with 96 mp3 files
description: Post-tool hook observation for terminal command execution
resource: agentmemory://observation/obs_mxymnx0u_0a3c706cf39d
tags: ["yt-dlp", "YouTube download", "playlist processing", "mp3 file counting", "terminal command execution", "commandrun"]
timestamp: 2026-12-22T11:35:44.622717+00:00
source: agentmemory
session_id: local-31084c560f6dcb05271b2465ccd536582847f1aeca7bf93c14fe6361a3c4c9d8
importance: 5
confidence: 1
---
# Summary

A terminal command completed successfully after sleeping for 420 seconds. It checked a yt-dlp log file, counted 96 mp3 files in the Top songs directory, and searched for errors in the log. The output indicates yt-dlp is running without a JavaScript runtime, which is deprecated and may result in missing formats.

## Facts
- Command: sleep 420; tail -c 300 /tmp/ytdlp_playlist.log; count mp3s in /Volumes/alpha/media/newmusic/Top songs; grep errors in log
- Duration: 420313 ms (~7 minutes), exit code 0, no error
- yt-dlp warning: YouTube extraction without JS runtime is deprecated, some formats may be missing
- 96 .mp3 files found in /Volumes/alpha/media/newmusic/Top songs
- Task ID: d6c144f5-544c-42e4-85af-cc00ab83a9f0

## Concepts
- yt-dlp
- YouTube download
- playlist processing
- mp3 file counting
- terminal command execution

## Files
- `/tmp/ytdlp_playlist.log`
- `/Volumes/alpha/media/newmusic/Top songs`

_Importance: 5 · Confidence: 1_
