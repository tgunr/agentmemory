---
type: CommandRun
title: Detect video freeze in stitched MP4 via frame hashing
description: Python script analyzing Ring_Barn_Stitched.mp4 23:45-24:55
resource: agentmemory://observation/obs_mu1bh5jr_c71f598a1d9a
tags: ["video freeze detection", "ffmpeg frame extraction", "MD5 frame hash comparison", "commandrun"]
timestamp: 2026-09-14T14:07:02.420088+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 5
confidence: 1
---
# Summary

A Python diagnostic script used ffmpeg to extract one frame per second from a stitched video over a 70-second window, then MD5-hashed consecutive frames to pinpoint a freeze. The analysis found identical frames beginning at 23:46:00 and persisting through the end of the sample, confirming a freeze of at least 70 seconds starting one minute into the checked range.

## Facts
- Command extracted 70 frames at 1fps from /Users/davec/Downloads/Evection/Ring_Barn_Stitched.mp4 between 23:45 and 24:55
- FFmpeg used with fps=1,scale=160:-1 to generate /tmp/stitched_fine_%04d.jpg frames
- MD5 hashes compared between consecutive frames to detect freeze (identical frames)
- Freeze starts at frame 1 (stitched timestamp 23:46:00)
- Freeze continues to end of 70-frame sample (at least through 24:55)
- Exit code 0, no error output

## Concepts
- video freeze detection
- ffmpeg frame extraction
- MD5 frame hash comparison

## Files
- `/Users/davec/Downloads/Evection/Ring_Barn_Stitched.mp4`
- `/tmp/stitched_fine_%04d.jpg`

_Importance: 5 · Confidence: 1_
