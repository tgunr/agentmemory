---
type: CommandRun
title: Downloaded TikTok video via yt-dlp
description: Portrait video from @mohs3njohari, 720x1280, ~4.2 min
resource: agentmemory://observation/obs_mtkdqo0a_2ff2da70f59e
tags: ["yt-dlp", "TikTok download", "video metadata", "H.265/HEVC", "commandrun"]
timestamp: 2026-09-02T17:38:20.549931+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 3
confidence: 1
---
# Summary

A TikTok video was downloaded successfully using yt-dlp with Chrome impersonation to bypass anti-bot protections. The resulting MP4 is a portrait 720x1280 H.265 video lasting about 4.2 minutes, saved to /tmp/tt/video.mp4.

## Facts
- Source URL: https://www.tiktok.com/@mohs3njohari/video/7677615492986703122
- Tool: yt-dlp with --impersonate chrome, installed via uvx from 'yt-dlp[default,curl-cffi]'
- Output file: /tmp/tt/video.mp4 (17,651,115 bytes)
- Video stream: bytevc1_720p_465246 (H.265/HEVC) at 720x1280, portrait orientation
- Duration: 252.30 seconds (~4.2 minutes)
- Audio and video formats merged into single MP4; original separate files deleted
- Command completed successfully with exit code 0 in ~33 seconds

## Concepts
- yt-dlp
- TikTok download
- video metadata
- H.265/HEVC

## Files
- `/tmp/tt/video.mp4`

_Importance: 3 · Confidence: 1_
