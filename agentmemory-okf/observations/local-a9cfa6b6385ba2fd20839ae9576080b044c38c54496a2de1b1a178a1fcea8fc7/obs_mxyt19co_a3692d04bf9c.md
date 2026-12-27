---
type: CommandRun
title: ffprobe and xxd inspection of two MP3 files
description: Ran in /alpha/media/music/Rockin Jukebox on "01 - Storm in my heart.mp3" and "94 - Maria.mp3"
resource: agentmemory://observation/obs_mxyt19co_a3692d04bf9c
tags: ["MP3", "ffprobe", "xxd hex dump", "ID3 tag", "VBR (variable bitrate)", "audio encoding inspection", "commandrun"]
timestamp: 2026-12-22T14:34:04.824680+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

Inspected two MP3 files with ffprobe and xxd to confirm their format, bitrate, duration, and encoder metadata. Both files are FFmpeg-encoded MP3s with ID3v2 tags and Xing VBR headers, running at 48000 Hz stereo. This establishes the baseline audio file characteristics for the Rockin Jukebox directory.

## Facts
- Command used ffprobe (head -20) and xxd (head -22) on both files
- Both files are MP3 (mp3float), 48000 Hz, stereo
- "01 - Storm in my heart.mp3": duration 00:02:39.72, bitrate 229 kb/s, encoder Lavf61.7.103 / Lavc61.19
- "94 - Maria.mp3": duration 00:03:25.63, bitrate 250 kb/s, encoder Lavf61.7.103 / Lavc61.19
- Hex dumps confirm ID3v2 header (starts with "ID3"), TSSE metadata frame, Xing VBR header, and LAVC61.1 signature
- Command completed successfully (status ok, 1292 ms, no error)

## Concepts
- MP3
- ffprobe
- xxd hex dump
- ID3 tag
- VBR (variable bitrate)
- audio encoding inspection

## Files
- `/alpha/media/music/Rockin Jukebox/01 - Storm in my heart.mp3`
- `/alpha/media/music/Rockin Jukebox/94 - Maria.mp3`

_Importance: 5 · Confidence: 1_
