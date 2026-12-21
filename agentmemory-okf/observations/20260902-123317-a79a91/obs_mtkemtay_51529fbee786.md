---
type: CommandRun
title: yt-dlp format list for TikTok video returned only header
description: Executed uvx yt-dlp with Chrome impersonation against a TikTok video URL
resource: agentmemory://observation/obs_mtkemtay_51529fbee786
tags: ["yt-dlp", "video format listing", "TikTok downloader", "uvx", "commandrun"]
timestamp: 2026-09-02T18:03:20.407232+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 3
confidence: 1
---
# Summary

A shell command was executed to list available video/audio formats for a TikTok video using yt-dlp via uvx with Chrome impersonation. The command completed successfully but returned only the column header with no actual format entries, suggesting either no formats were detected or output was filtered out by the grep/head pipeline.

## Facts
- Command ran via hermes_tools.terminal with 300s timeout
- Used uvx --from 'yt-dlp[default,curl-cffi]' yt-dlp --impersonate chrome -F --no-playlist
- Target URL: https://www.tiktok.com/@mohs3njohari/video/7677615492986703122
- Output contained only the header row: ID EXT RESOLUTION | FILESIZE TBR PROTO | VCODEC VBR ACODEC MORE INFO
- Exit code 0, duration 23.87 seconds, 100 bytes total output

## Concepts
- yt-dlp
- video format listing
- TikTok downloader
- uvx

_Importance: 3 · Confidence: 1_
