---
type: CommandRun
title: FFmpeg frame extraction from Ring camera video
description: Extracted all frames from Ring_Barn_20260912_2008.mp4 to JPEG sequence
resource: agentmemory://observation/obs_mu1bcqqs_42e3798b1067
tags: ["FFmpeg", "video frame extraction", "image sequence", "commandrun"]
timestamp: 2026-09-14T14:03:36.672409+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 4
confidence: 1
---
# Summary

FFmpeg extracted every frame from a Ring camera video file using the select and scale video filters, saving them as numbered JPEG images in /tmp. The command completed successfully with 5784 frames from roughly 4:18 of footage, demonstrating rapid batch frame extraction for analysis or processing.

## Facts
- Source video: /Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_2008.mp4
- 5784 frames extracted successfully
- Video duration approximately 4 minutes 18 seconds
- Output scaled to 320px width with automatic height
- Processing speed approximately 63.4x realtime
- Exit code: 0

## Concepts
- FFmpeg
- video frame extraction
- image sequence

## Files
- `/Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_2008.mp4`
- `/tmp/ring_2008_allframes_*.jpg`

_Importance: 4 · Confidence: 1_
