---
type: CommandRun
title: Detected 5-second freeze in stitched video at 32:30
description: Python script sampled video frames and compared MD5 hashes
resource: agentmemory://observation/obs_mu1c2jvx_1239d8e8b930
tags: ["video freeze detection", "ffmpeg frame extraction", "MD5 frame comparison", "video QA", "commandrun"]
timestamp: 2026-09-14T14:23:40.834962+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 4
confidence: 1
---
# Summary

A Python script sampled the stitched video at 2 fps between 32:30 and 32:50, then compared consecutive frame hashes to detect static regions. It found a 5-second freeze spanning frames 2-11, with 30 unique frames out of 40 sampled, indicating a video quality issue in the stitched output.

## Facts
- Command ran python3 script using ffmpeg to extract frames from /Users/davec/Downloads/Evection/Ring_Barn_Stitched.mp4 at 00:32:30 for 20 seconds
- ffmpeg used fps=2, scale=160:-1 producing /tmp/orig_transition_%04d.jpg
- 40 frames extracted total over the 20-second window
- MD5 hash comparison detected a FREEZE at frames 2-11 (10 frames, 5.0 seconds)
- Result: 30 unique frames out of 40 sampled frames

## Concepts
- video freeze detection
- ffmpeg frame extraction
- MD5 frame comparison
- video QA

## Files
- `/Users/davec/Downloads/Evection/Ring_Barn_Stitched.mp4`

_Importance: 4 · Confidence: 1_
