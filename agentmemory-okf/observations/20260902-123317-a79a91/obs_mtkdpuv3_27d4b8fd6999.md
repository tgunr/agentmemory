---
type: CommandRun
title: TikTok video download via yt-dlp failed
description: Ran yt-dlp through uvx in /tmp/tt to download TikTok video 7677615492986703122
resource: agentmemory://observation/obs_mtkdpuv3_27d4b8fd6999
tags: ["yt-dlp", "TikTok video download", "uvx package runner", "extractor impersonation", "commandrun"]
timestamp: 2026-09-02T17:37:42.779815+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 4
confidence: 1
---
# Summary

Attempted to download a TikTok video using yt-dlp run through uvx. The extractor warned that no impersonation target was available and ultimately received an unexpected response from the webpage request, leaving a 511-byte invalid MP4 file missing the moov atom. ffprobe could not process the file, confirming the download failed.

## Facts
- Command used uvx --from yt-dlp[default] yt-dlp to download https://www.tiktok.com/@mohs3njohari/video/7677615492986703122 to /tmp/tt/video.mp4
- yt-dlp and pycryptodomex were downloaded and installed via uvx
- Warning: no impersonate target available for TikTok extractor impersonation
- Error: Unexpected response from webpage request; download failed
- /tmp/tt/video.mp4 is 511 bytes and invalid; ffprobe reports moov atom not found
- Exit code 0, duration 24.52s, 952 bytes output captured

## Concepts
- yt-dlp
- TikTok video download
- uvx package runner
- extractor impersonation

## Files
- `/tmp/tt/video.mp4`

_Importance: 4 · Confidence: 1_
