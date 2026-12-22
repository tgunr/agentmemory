---
type: CommandRun
title: FFmpeg frame extraction from barn video
description: Extracted every 30th frame from Ring_Barn_20260912_2008.mp4 at 320px width
resource: agentmemory://observation/obs_mu1bcd9x_52cf0f011b60
tags: ["ffmpeg", "frame extraction", "video sampling", "image sequence", "commandrun"]
timestamp: 2026-09-14T14:03:19.216044+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 5
confidence: 1
---
# Summary

FFmpeg extracted every 30th frame from a 4-minute 17-second barn video, scaled each frame to 320px width, and saved 193 JPEG frames to /tmp/ring_2008_frames_%03d.jpg. The command completed successfully in about 3 seconds at roughly 82x realtime speed.

## Facts
- Command: ffmpeg -y -i "/Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_2008.mp4" -vf "select='not(mod(n\,30))',scale=320:-1" -vsync vfr /tmp/ring_2008_frames_%03d.jpg
- Filter selected every 30th frame and scaled to 320px width preserving aspect ratio
- Output frames saved as /tmp/ring_2008_frames_%03d.jpg
- Total frames extracted: 193 (verified by ls | wc -l)
- Processing completed at ~82.3x speed, elapsed 3.12 seconds, video duration ~4:17.40
- Exit code 0, no errors

## Concepts
- ffmpeg
- frame extraction
- video sampling
- image sequence

## Files
- `/tmp/ring_2008_frames_%03d.jpg`
- `/Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_2008.mp4`

_Importance: 5 · Confidence: 1_
