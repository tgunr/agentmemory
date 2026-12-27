---
type: CommandRun
title: video.mp4 is an Access Denied HTML page; yt-dlp missing
description: Executed terminal commands in /tmp/tt to inspect video.mp4 and check download tools
resource: agentmemory://observation/obs_mtkdont4_c162c3a176b5
tags: ["yt-dlp", "video download", "Access Denied", "TikTok", "EdgeSuite/Akamai", "HTML error page", "commandrun"]
timestamp: 2026-09-02T17:36:46.980182+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 5
confidence: 1
---
# Summary

Attempted to inspect video.mp4 and verify yt-dlp/gallery-dl availability in /tmp/tt. The .mp4 file is not a video but an Akamai EdgeSuite "Access Denied" HTML page for a TikTok video URL, indicating the download was blocked. yt-dlp is not installed in the environment, so automated video downloading is currently unavailable.

## Facts
- Ran commands: cd /tmp/tt; cat video.mp4 | head -c 600; which yt-dlp gallery-dl; yt-dlp --version
- video.mp4 (511 bytes) contains an HTML "Access Denied" page from http://v16-webapp-prime.us.tiktok.com/video/tos/alisg/tos-alisg-pve-0037c001/ocVoh0Q8IijvmujAiX1CMBuAREiXu7kfwAMiGI/
- Error reference: #18.eeedd417.1788370573.3442ba37; error doc: https://errors.edgesuite.net/18.eeedd417.1788370573.3442ba37
- yt-dlp: command not found; gallery-dl check produced no positive match
- Exit code 0, duration 21.85s, output captured 599 bytes

## Concepts
- yt-dlp
- video download
- Access Denied
- TikTok
- EdgeSuite/Akamai
- HTML error page

## Files
- `/tmp/tt/video.mp4`

_Importance: 5 · Confidence: 1_
