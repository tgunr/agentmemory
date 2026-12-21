---
type: CommandRun
title: FFmpeg extracted every 30th frame from Ring_Barn video
description: Terminal command run with ffmpeg and ls
resource: agentmemory://observation/obs_mu1b7mb5_6acf98c17cb3
tags: ["FFmpeg video frame extraction", "Video sampling filter", "commandrun"]
timestamp: 2026-09-14T13:59:37.640098+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 4
confidence: 1
---
# Summary

FFmpeg was run to extract sampled frames from a barn video, selecting every 30th frame and scaling width to 320 pixels. The command completed successfully in under 4 seconds, producing 193 JPEG frames in /tmp/. The ls output confirms the first five frames were written with expected file sizes.

## Facts
- Source video: /Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_2008.mp4
- FFmpeg filter: select='not(mod(n\,30))',scale=320:-1 with -vsync vfr
- Output frames saved to /tmp/ring_2008_frames_%03d.jpg
- 193 total frames extracted in ~3.98 seconds at ~64.6x speed
- First 5 output files: 001.jpg through 005.jpg, each 15-20KB
- Command exit code: 0 (success)

## Concepts
- FFmpeg video frame extraction
- Video sampling filter

## Files
- `/Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_2008.mp4`
- `/tmp/ring_2008_frames_%03d.jpg`

_Importance: 4 · Confidence: 1_
