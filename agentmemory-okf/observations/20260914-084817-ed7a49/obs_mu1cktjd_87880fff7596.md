---
type: CommandRun
title: ffmpeg extracts 40 JPEG frames from Ring Barn video segment
description: Verifying Ring_Barn_Stitched_Fixed.mp4 is processable at 2 fps, 160px width
resource: agentmemory://observation/obs_mu1cktjd_87880fff7596
tags: ["ffmpeg", "video frame extraction", "image2 muxer", "commandrun"]
timestamp: 2026-09-14T14:37:53.157625+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 3
confidence: 1
---
# Summary

Ran ffmpeg to extract 40 JPEG frames from a 20-second segment of the fixed Ring Barn video at 2 fps and 160px width. The command succeeded with exit code 0, confirming the stitched/fixed MP4 file is decodable and frame extraction works as expected.

## Facts
- Command extracted frames from /Users/davec/Downloads/Evection/Ring_Barn_Stitched_Fixed.mp4 starting at 00:32:30 for 20 seconds
- Used ffmpeg filters: fps=2, scale=160:-1
- Output written to /tmp/check_fixed_v2_%04d.jpg
- 40 frames produced (exit code 0), processing speed 90.3x realtime
- Command: ffmpeg -y -ss 00:32:30 -i [input] -t 20 -vf "fps=2,scale=160:-1" /tmp/check_fixed_v2_%04d.jpg

## Concepts
- ffmpeg
- video frame extraction
- image2 muxer

## Files
- `/Users/davec/Downloads/Evection/Ring_Barn_Stitched_Fixed.mp4`
- `/tmp/check_fixed_v2_%04d.jpg`

_Importance: 3 · Confidence: 1_
