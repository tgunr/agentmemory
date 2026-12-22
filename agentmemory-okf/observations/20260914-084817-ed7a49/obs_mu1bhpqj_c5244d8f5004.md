---
type: CommandRun
title: Extracted and hashed video frames around 32:30 in stitched MP4
description: Verifying visual content near the 1956->2008 transition in Ring_Barn_Stitched.mp4
resource: agentmemory://observation/obs_mu1bhpqj_c5244d8f5004
tags: ["video frame extraction", "ffmpeg", "stitched video transition analysis", "MD5 hash comparison", "commandrun"]
timestamp: 2026-09-14T14:07:28.646092+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 5
confidence: 1
---
# Summary

A diagnostic Python script extracted 20 one-per-second frames from the stitched video around the 32:30 mark to inspect the transition region between source segments. The identical hashes across frames 2-6 reveal a static period in that area, while surrounding frames vary, helping confirm how the stitch handles content around that boundary.

## Facts
- Ran a Python script that used ffmpeg to extract 20 frames at 1 fps starting at 00:32:30 from /Users/davec/Downloads/Evection/Ring_Barn_Stitched.mp4
- Frames were scaled to 160px width and saved as /tmp/stitched_trans_%04d.jpg
- MD5 hashes show frames 0002 through 0006 are identical (030f6f3f2090), indicating static/frozen content around 32:31-32:35
- Frame 0001 differs (6fd69f70bd80), and frames 0007-0020 are all unique hashes
- Command completed with exit code 0 and no errors

## Concepts
- video frame extraction
- ffmpeg
- stitched video transition analysis
- MD5 hash comparison

## Files
- `/Users/davec/Downloads/Evection/Ring_Barn_Stitched.mp4`
- `/tmp/stitched_trans_%04d.jpg`

_Importance: 5 · Confidence: 1_
