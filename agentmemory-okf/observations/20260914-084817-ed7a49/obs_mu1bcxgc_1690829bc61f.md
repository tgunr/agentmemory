---
type: CommandRun
title: Extract video frames with ffmpeg from Ring_Barn_Stitched.mp4
description: Terminal command extracted 4 JPEG frames at 24:00-24:15
resource: agentmemory://observation/obs_mu1bcxgc_1690829bc61f
tags: ["ffmpeg frame extraction", "image2 encoder", "video thumbnail generation", "commandrun"]
timestamp: 2026-09-14T14:03:45.363188+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 5
confidence: 1
---
# Summary

The terminal command used ffmpeg to extract single JPEG frames from a 48-minute h264 video at four timestamps around the 24-minute mark. Despite a warning about the image sequence pattern, all frames were generated successfully and listed.

## Facts
- ffmpeg version 8.0.1 built with Apple clang 17.0.0 on macOS
- Source: /Users/davec/Downloads/Evection/Ring_Barn_Stitched.mp4, h264 High, 1920x1080, 19.73 fps, 48:29 duration, 2359 kb/s
- Extracted frames at 00:24:00, 00:24:05, 00:24:10, 00:24:15 to /tmp/stitched_t24m.jpg, /tmp/stitched_t24m5.jpg, /tmp/stitched_t24m10.jpg, /tmp/stitched_t24m15.jpg
- ffmpeg warned to use -update option for single-image output with image2 encoder
- Command chain included ls -l /tmp/stitched_t24m*.jpg to list output files

## Concepts
- ffmpeg frame extraction
- image2 encoder
- video thumbnail generation

## Files
- `/Users/davec/Downloads/Evection/Ring_Barn_Stitched.mp4`
- `/tmp/stitched_t24m.jpg`
- `/tmp/stitched_t24m5.jpg`
- `/tmp/stitched_t24m10.jpg`
- `/tmp/stitched_t24m15.jpg`

_Importance: 5 · Confidence: 1_
