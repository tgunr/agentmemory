---
type: CommandRun
title: YouTube Music video unavailable across all yt-dlp clients
description: yt-dlp tested 8 YouTube player clients for video ieXn7Tb7IoA; all returned "Video unavailable"
resource: agentmemory://observation/obs_mxz1byek_97d4bc4bc60f
tags: ["yt-dlp extractor args youtube player_client", "YouTube video availability probing", "YouTube Music API client variants", "commandrun"]
timestamp: 2026-12-22T18:26:20.780744+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 4
confidence: 1
---
# Summary

A shell command used yt-dlp with --skip-download to probe whether a YouTube Music video is playable across 8 different YouTube player clients. Every client returned the same "Video unavailable" error, indicating the video is region-restricted, removed, or otherwise inaccessible regardless of client variant. The terminal command itself completed successfully (exit 0), so this is a content availability result, not a tool failure.

## Facts
- Command ran via terminal tool, duration 12603ms, exit_code 0, tool status ok
- Tested clients: web_music, android_music, ios_music, tv_simply, web_safari, android_vr, mweb, ios
- Target video ID: ieXn7Tb7IoA on music.youtube.com
- All 8 clients returned ERROR: [youtube] ieXn7Tb7IoA: Video unavailable. This video is not available
- No tool-level error; yt-dlp extraction failed consistently across clients

## Concepts
- yt-dlp extractor args youtube player_client
- YouTube video availability probing
- YouTube Music API client variants

## Files
- `/tmp`

_Importance: 4 · Confidence: 1_
