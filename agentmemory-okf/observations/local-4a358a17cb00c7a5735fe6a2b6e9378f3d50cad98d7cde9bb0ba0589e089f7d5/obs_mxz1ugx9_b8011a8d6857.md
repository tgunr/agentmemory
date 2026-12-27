---
type: CommandRun
title: yt-dlp extraction log shows unavailable video and missing JS runtime
description: Reading ytdlp_playlist log file via terminal cat
resource: agentmemory://observation/obs_mxz1ugx9_b8011a8d6857
tags: ["yt-dlp", "YouTube extraction", "JavaScript runtime", "video unavailable", "commandrun"]
timestamp: 2026-12-22T18:40:44.589777+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 3
confidence: 1
---
# Summary

The terminal command read a yt-dlp playlist log file showing extraction failure for a YouTube Music URL. The log indicates no JavaScript runtime is available (only deno by default) and reports the target video as unavailable. Although yt-dlp logged an ERROR, the shell exit code was 0, so the tool call itself succeeded.

## Facts
- Command: cat /home/davec/.hermes/cache/scratch/ytdlp_playlist.pYhkbc.log
- yt-dlp failed with: "This video is unavailable" for a YouTube Music URL
- Warning: No supported JavaScript runtime found; only deno enabled by default
- Shell exit code was 0 despite yt-dlp logging an ERROR
- Task ID: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5

## Concepts
- yt-dlp
- YouTube extraction
- JavaScript runtime
- video unavailable

## Files
- `/home/davec/.hermes/cache/scratch/ytdlp_playlist.pYhkbc.log`

_Importance: 3 · Confidence: 1_
