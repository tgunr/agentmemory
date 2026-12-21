---
type: CommandRun
title: Extract single frame from video at 20-minute mark
description: ffmpeg frame extraction from Ring_Barn_Stitched.mp4
resource: agentmemory://observation/obs_mu1bae9v_1ffcf46d4852
tags: ["ffmpeg", "video frame extraction", "thumbnail generation", "image2 muxer", "commandrun"]
timestamp: 2026-09-14T14:01:47.192366+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 3
confidence: 1
---
# Summary

ffmpeg was used to extract a single thumbnail frame at the 20-minute mark from a stitched video file. The extraction succeeded despite a codec warning about single-image output syntax, producing a 183KB JPEG at /tmp/stitched_20min.jpg.

## Facts
- ffmpeg extracted frame 1 at timestamp 00:20:00 from "/Users/davec/Downloads/Evection/Ring_Barn_Stitched.mp4"
- Output image saved as /tmp/stitched_20min.jpg, size 183063 bytes
- ffmpeg warning: use %03d pattern or -update option for single image output
- Command completed with exit code 0 in approximately 0.05 seconds

## Concepts
- ffmpeg
- video frame extraction
- thumbnail generation
- image2 muxer

## Files
- `/Users/davec/Downloads/Evection/Ring_Barn_Stitched.mp4`
- `/tmp/stitched_20min.jpg`

_Importance: 3 · Confidence: 1_
