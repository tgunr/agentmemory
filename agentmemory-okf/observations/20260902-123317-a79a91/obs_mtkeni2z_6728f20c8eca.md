---
type: CommandRun
title: yt-dlp lists available formats for TikTok video
description: Ran yt-dlp via uvx in /tmp/tt to inspect TikTok video 7677615492986703122
resource: agentmemory://observation/obs_mtkeni2z_6728f20c8eca
tags: ["yt-dlp", "video format extraction", "TikTok downloader", "commandrun"]
timestamp: 2026-09-02T18:03:52.519355+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 3
confidence: 1
---
# Summary

Executed yt-dlp through uvx with Chrome impersonation to list available formats for a TikTok video. The command succeeded, revealing audio-only and multiple video format options ranging from 540p h264 to 720p h265 variants, all delivered over https.

## Facts
- Command: uvx --from 'yt-dlp[default,curl-cffi]' yt-dlp --impersonate chrome -F --no-playlist 'https://www.tiktok.com/@mohs3njohari/video/7677615492986703122'
- Video ID: 7677615492986703122
- Available formats include audio-only mp3, h264 540p (576x1024, ~35.56MiB, 1182k), and h265 bytevc1 variants at 540p and 720p (720x1280)
- Exit code 0, duration 22.84s, output captured successfully

## Concepts
- yt-dlp
- video format extraction
- TikTok downloader

## Files
- `/tmp/tt`

_Importance: 3 · Confidence: 1_
