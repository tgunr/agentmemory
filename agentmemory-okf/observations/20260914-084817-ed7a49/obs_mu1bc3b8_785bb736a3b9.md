---
type: CommandRun
title: Extracted four JPEG frames from barn security video using ffmpeg
description: Ran ffmpeg -ss seeks at 30s, 50s, 110s, 230s on Ring_Barn_20260912_2008.mp4 and listed outputs
resource: agentmemory://observation/obs_mu1bc3b8_785bb736a3b9
tags: ["ffmpeg frame extraction", "image2 muxer single image output", "video thumbnail generation", "commandrun"]
timestamp: 2026-09-14T14:03:06.305329+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 5
confidence: 1
---
# Summary

Ran a chained ffmpeg command to extract one JPEG frame at four timestamps from a 4-minute 19-second h264 barn security video, then listed the resulting files in /tmp. The command output was truncated but confirms the source codec, resolution, and bitrate details.

## Facts
- Source video: /Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_2008.mp4
- Video duration: 00:04:19.16, h264 High, 1920x1080, 22.38 fps, 1989 kb/s
- Audio: aac LC, 16000 Hz, mono, 68 kb/s
- ffmpeg version 8.0.1 built with Apple clang 17.0.0
- Extraction timestamps: 00:00:30, 00:00:50, 00:01:10, 00:02:30
- Output files: /tmp/ring_2008_t30.jpg, /tmp/ring_2008_t50.jpg, /tmp/ring_2008_t110.jpg, /tmp/ring_2008_t230.jpg
- ffmpeg warned single-image output should use -update option or %03d pattern for image2 muxer

## Concepts
- ffmpeg frame extraction
- image2 muxer single image output
- video thumbnail generation

## Files
- `/Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_2008.mp4`
- `/tmp/ring_2008_t30.jpg`
- `/tmp/ring_2008_t50.jpg`
- `/tmp/ring_2008_t110.jpg`
- `/tmp/ring_2008_t230.jpg`

_Importance: 5 · Confidence: 1_
