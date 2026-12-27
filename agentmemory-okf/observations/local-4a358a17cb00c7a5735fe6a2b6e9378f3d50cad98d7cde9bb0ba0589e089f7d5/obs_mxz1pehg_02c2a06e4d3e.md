---
type: CommandRun
title: Analyzed yt-dlp playlist log for errors and warnings
description: Terminal grep on ytdlp_playlist.Vqh5AI.log found unavailable video errors
resource: agentmemory://observation/obs_mxz1pehg_02c2a06e4d3e
tags: ["yt-dlp log analysis", "terminal grep", "YouTube video unavailable errors", "commandrun"]
timestamp: 2026-12-22T18:36:48.148719+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 4
confidence: 1
---
# Summary

A terminal command searched a yt-dlp playlist log file for ERROR and WARNING lines, filtering out JavaScript runtime noise. The results show multiple unavailable YouTube videos and a note that YouTube Music is not directly supported. This matters for diagnosing playlist download failures and identifying which videos could not be retrieved.

## Facts
- Command: grep -n -E 'ERROR|WARNING' /home/davec/.hermes/cache/scratch/ytdlp_playlist.Vqh5AI.log | grep -v 'JavaScript runtime' | sed 's/^[0-9]*://' | sort | uniq -c | sort -rn | head -30
- Found 1 WARNING: YouTube said INFO - 10 unavailable videos are hidden
- Found 1 WARNING: YouTube Music not directly supported, redirecting to youtube.com playlist
- Found 10 ERROR lines for unavailable videos with IDs: utFb4VbTMvY, UePCDkouNf8, TjmOGtTBU78, qRO7Kh2SD30, qQveXNnbkN8, PEy6968xO-I, --LeQjpyHp8, k2ANB6oh09Y, ieXn7Tb7IoA, 9nraC4mRlzY
- Exit code 0, duration 784ms, no error

## Concepts
- yt-dlp log analysis
- terminal grep
- YouTube video unavailable errors

## Files
- `/home/davec/.hermes/cache/scratch/ytdlp_playlist.Vqh5AI.log`

_Importance: 4 · Confidence: 1_
