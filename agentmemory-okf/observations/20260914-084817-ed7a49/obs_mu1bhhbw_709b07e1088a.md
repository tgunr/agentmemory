---
type: CommandRun
title: Video freeze detection on Ring_Barn_20260912_1956.mp4
description: Checked source offset 180-260s for frozen frames
resource: agentmemory://observation/obs_mu1bhhbw_709b07e1088a
tags: ["video freeze detection", "ffmpeg frame extraction", "MD5 hash comparison", "commandrun"]
timestamp: 2026-09-14T14:07:17.751792+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 4
confidence: 1
---
# Summary

Ran a Python diagnostic script to check the source video for freeze artifacts in the 180-260 second range (corresponding to stitched segment 23:36-24:36). The script extracted one frame per second, hashed them with MD5, and searched for runs of 5+ identical frames. No freeze was detected, indicating the source segment is motion-stable in that interval.

## Facts
- Source video: /Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_1956.mp4
- Extracted 80 frames at 1fps from offset 180s to 260s using ffmpeg fps=1,scale=160:-1
- Computed MD5 hashes of all extracted frames to detect identical runs
- No freeze detected: no runs of 5+ identical consecutive frames found
- Command exited with code 0, output: "Checked 80 frames from source offset 180-260s"

## Concepts
- video freeze detection
- ffmpeg frame extraction
- MD5 hash comparison

## Files
- `/Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_1956.mp4`
- `/tmp/src_1956_fine_%04d.jpg`

_Importance: 4 · Confidence: 1_
