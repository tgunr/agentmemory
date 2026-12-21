---
type: CommandRun
title: Extract video frames with ffmpeg
description: Extracted 3 frames from Ring_Barn_Stitched.mp4 at 00:20:08-10
resource: agentmemory://observation/obs_mu1bak88_613b7c8974eb
tags: ["ffmpeg", "video frame extraction", "image2 muxer", "commandrun"]
timestamp: 2026-09-14T14:01:54.915372+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 4
confidence: 1
---
# Summary

ffmpeg extracted single JPEG frames from specific timestamps in a video file using -ss seeking and -frames:v 1. The command processed three consecutive seconds from a 48-minute h264 video and listed the results, though terminal output was truncated before completion.

## Facts
- ffmpeg version 8.0.1 on macOS built with Apple clang 17.0.0
- Source video: /Users/davec/Downloads/Evection/Ring_Barn_Stitched.mp4, duration 00:48:29.94, h264 1920x1080, 19.73 fps, 2295 kb/s
- Audio stream: aac LC, 16000 Hz, mono, 61 kb/s
- Target output frames: /tmp/stitched_2008.jpg, /tmp/stitched_2009.jpg, /tmp/stitched_2010.jpg at timestamps 00:20:08, 00:20:09, 00:20:10
- ffmpeg warned that output filename lacks image sequence pattern or -update option for single-image writing
- Command chained three ffmpeg extractions followed by ls -l /tmp/stitched_200*.jpg; output truncated mid-execution

## Concepts
- ffmpeg
- video frame extraction
- image2 muxer

## Files
- `/Users/davec/Downloads/Evection/Ring_Barn_Stitched.mp4`
- `/tmp/stitched_2008.jpg`
- `/tmp/stitched_2009.jpg`
- `/tmp/stitched_2010.jpg`

_Importance: 4 · Confidence: 1_
