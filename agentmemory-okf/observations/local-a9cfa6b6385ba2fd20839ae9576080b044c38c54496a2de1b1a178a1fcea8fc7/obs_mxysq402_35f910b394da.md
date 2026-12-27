---
type: CommandRun
title: Inspected protected m4p audio file metadata
description: mdls and ffprobe on 01 Maria.m4p
resource: agentmemory://observation/obs_mxysq402_35f910b394da
tags: ["audio metadata inspection", "ffprobe", "mdls", "DRM-protected audio", "m4p format", "commandrun"]
timestamp: 2026-12-22T14:25:24.674132+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

Ran mdls and ffprobe to inspect metadata of a protected Apple Music m4p file. The file is DRM-protected MPEG-4 audio with duration ~3:25 at 264 kbps; ffprobe confirms drms stream format. Relevant for understanding audio file handling and DRM constraints.

## Facts
- Command ran mdls and ffprobe on /Users/davec/Music/Music/Media.localized/Apple Music/Rockin' Jukebox/Maria - Single/01 Maria.m4p
- File is protected MPEG-4 audio (com.apple.protected-mpeg-4-audio), .m4p extension
- Duration 205.59s, bitrate 264078, 2 channels, 44100 Hz sample rate
- File size 7384135 bytes, created 2026-09-06
- ffprobe indicates DRM-protected stream (drms format), channel element 2.0 warning
- Metadata: account davec@mac.com, copyright ℗ 2026 12421051 Records DK, sort name Maria, sort album Maria - Single

## Concepts
- audio metadata inspection
- ffprobe
- mdls
- DRM-protected audio
- m4p format

## Files
- `/Users/davec/Music/Music/Media.localized/Apple Music/Rockin' Jukebox/Maria - Single/01 Maria.m4p`

_Importance: 4 · Confidence: 1_
