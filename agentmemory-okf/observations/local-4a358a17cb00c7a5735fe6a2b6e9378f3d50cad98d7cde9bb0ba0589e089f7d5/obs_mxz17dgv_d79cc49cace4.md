---
type: CommandRun
title: Probe YouTube video availability for ieXn7Tb7IoA
description: yt-dlp and curl checks against multiple endpoints
resource: agentmemory://observation/obs_mxz17dgv_d79cc49cace4
tags: ["yt-dlp", "YouTube availability check", "video unavailable", "commandrun"]
timestamp: 2026-12-22T18:22:47.023901+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 3
confidence: 1
---
# Summary

A YouTube video ID (ieXn7Tb7IoA) was probed via yt-dlp and curl to determine availability. Both standard and android client extraction failed with "video not available," indicating the video is removed, private, or region-locked; the HTTP 200 from YouTube Music is just the page shell and does not confirm playback availability.

## Facts
- Video ID ieXn7Tb7IoA reported unavailable by yt-dlp on youtube.com/v/ URL
- yt-dlp with youtube:player_client=android also reports "This video is not available"
- music.youtube.com/watch?v=ieXn7Tb7IoA returns HTTP 200 (page shell only)
- Exit code 0 despite yt-dlp errors because pipeline ended with tail

## Concepts
- yt-dlp
- YouTube availability check
- video unavailable

_Importance: 3 · Confidence: 1_
