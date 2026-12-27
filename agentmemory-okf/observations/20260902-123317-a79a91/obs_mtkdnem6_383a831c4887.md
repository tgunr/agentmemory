---
type: CommandRun
title: Extracted TikTok video URL and verified toolchain
description: Parsed page JSON for video metadata and checked ffmpeg/ffprobe/swift/tesseract availability
resource: agentmemory://observation/obs_mtkdnem6_383a831c4887
tags: ["JSON parsing", "TikTok video extraction", "ffmpeg toolchain", "Swift 6.4", "commandrun"]
timestamp: 2026-09-02T17:35:48.410745+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 5
confidence: 1
---
# Summary

The code scraped a TikTok page HTML to extract video metadata (playAddr, bitrate, duration) from the embedded JSON data, then verified that ffmpeg, ffprobe, swift, and tesseract are installed on the system. All required tools are available, including Swift 6.4 on macOS arm64.

## Facts
- Extracted playAddr: https://v16-webapp-prime.us.tiktok.com/video/tos/alisg/tos-alisg-pve-0037c001/ocVoh0Q8IijvmujAiX1CMBuAREiXu7kfwAMiGI/?a=1988&bti=ODszNWYuMDE6&&bt=1154&ft=4KJMyM
- Video bitrate: 1182454, duration: 252
- Tools available: ffmpeg (/opt/homebrew/bin/ffmpeg), ffprobe (/opt/homebrew/bin/ffprobe), swift (/usr/bin/swift), tesseract (/opt/homebrew/bin/tesseract)
- Swift version 6.4 (swiftlang-6.4.0.20.104 clang-2100.3.20.102), target arm64-apple-macosx27.0.0
- Parsed HTML from /tmp/tt/page.html using __UNIVERSAL_DATA_FOR_REHYDRATION__ script tag

## Concepts
- JSON parsing
- TikTok video extraction
- ffmpeg toolchain
- Swift 6.4

## Files
- `/tmp/tt/page.html`

_Importance: 5 · Confidence: 1_
