---
type: CommandRun
title: yt-dlp YouTube video UNPLAYABLE diagnostic
description: Terminal diagnostic for YouTube video ieXn7Tb7IoA using yt-dlp web player
resource: agentmemory://observation/obs_mxz17rnd_97d929f9c83b
tags: ["yt-dlp", "YouTube extractor", "playability status", "UNPLAYABLE", "player_client=web", "commandrun"]
timestamp: 2026-12-22T18:23:05.401304+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 4
confidence: 1
---
# Summary

A yt-dlp attempt to inspect YouTube video ieXn7Tb7IoA failed because the web player marked the video UNPLAYABLE. The output showed a video unavailable error and a no-formats extractor failure. No yt-dlp configuration directories were present in the expected user paths.

## Facts
- Ran yt-dlp with --skip-download and --extractor-args 'youtube:player_client=web' for https://www.youtube.com/watch?v=ieXn7Tb7IoA from /private/tmp.
- Debug output reported YouTube web player response playability status: UNPLAYABLE.
- Output included ERROR: [youtube] ieXn7Tb7IoA: Video unavailable. This video is not available.
- Trace showed self.raise_no_formats(reason, expected=True) and raise ExtractorError(msg, expected=expected, video_id=video_id).
- Checked /Users/davec/Library/Application Support/yt-dlp and /Users/davec/.config/yt-dlp; both paths did not exist.

## Concepts
- yt-dlp
- YouTube extractor
- playability status
- UNPLAYABLE
- player_client=web

_Importance: 4 · Confidence: 1_
