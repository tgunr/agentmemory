---
type: CommandRun
title: Listed and probed MP3 files in Tommy T - Videos directory
description: Terminal command listing media directory and checking ffprobe tags on two sample MP3s
resource: agentmemory://observation/obs_mxyz22jt_d99a359a7e31
tags: ["ffprobe metadata inspection", "MP3 file inventory", "media library directory listing", "commandrun"]
timestamp: 2026-12-22T17:22:40.361655+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 3
confidence: 1
---
# Summary

A terminal command listed the contents of /alpha/media/music/Tommy T - Videos, confirming 26 MP3 files with sizes ranging from ~5MB to ~84MB. ffprobe was run on two sample files, both showing they were encoded with Lavf61.7.103 (FFmpeg/libavformat). This appears to be a media library inventory/metadata check.

## Facts
- Directory: /alpha/media/music/Tommy T - Videos contains 26 MP3 files
- Sample file 21 - Tommy T - Teenage Dream.mp3: duration=237.576000, TAG:encoder=Lavf61.7.103
- Sample file 01 - Tommy T - When Angels Fall.mp3: duration=292.128000, TAG:encoder=Lavf61.7.103
- Largest file: 04 - Tommy T - Christmas Dreams - My First Christmas Album -.mp3 at 83,814,140 bytes
- All files owned by davec:davec, directory permissions drwxrwxr-x
- Command completed successfully with exit_code 0, duration 805ms

## Concepts
- ffprobe metadata inspection
- MP3 file inventory
- media library directory listing

## Files
- `/alpha/media/music/Tommy T - Videos`

_Importance: 3 · Confidence: 1_
