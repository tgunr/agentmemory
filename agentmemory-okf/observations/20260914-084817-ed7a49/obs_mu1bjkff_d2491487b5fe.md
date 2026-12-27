---
type: CommandRun
title: Analyzed stitched video transition frames
description: Verified 1956-to-2008 transition boundary in Ring_Barn_Stitched.mp4
resource: agentmemory://observation/obs_mu1bjkff_d2491487b5fe
tags: ["video frame analysis", "ffmpeg frame extraction", "MD5 hash comparison", "stitched video transition verification", "commandrun"]
timestamp: 2026-09-14T14:08:55.079292+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 5
confidence: 1
---
# Summary

A Python script extracted 40 frames from the stitched video around the expected 1956/2008 transition point and computed MD5 hashes to detect visual changes. Frames 1-11 are identical, then frame 12 onwards show changing hashes, indicating the transition occurs near 32:36 in the stitched video.

## Facts
- Video file: /Users/davec/Downloads/Evection/Ring_Barn_Stitched.mp4
- Extracted 40 frames from 00:32:30 to 00:32:40 at 2fps using ffmpeg
- Frame 0 hash: ede22a86e2be; frames 1-11 identical hash: 3a85019339f0
- Frame 12 begins changing hash (6b1995a692c5), transition visible around 32:36
- Exit code 0, no errors

## Concepts
- video frame analysis
- ffmpeg frame extraction
- MD5 hash comparison
- stitched video transition verification

## Files
- `/Users/davec/Downloads/Evection/Ring_Barn_Stitched.mp4`
- `/tmp/stitched_boundary_%04d.jpg`

_Importance: 5 · Confidence: 1_
