---
type: CommandRun
title: Video freeze detection on Ring_Barn_2008 clip
description: Extracted 30 frames at 2fps from first 15s; no identical consecutive frames found
resource: agentmemory://observation/obs_mu1c29mk_d29bae4e933b
tags: ["ffmpeg frame extraction", "video freeze detection", "MD5 frame hashing", "commandrun"]
timestamp: 2026-09-14T14:23:27.545032+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 4
confidence: 1
---
# Summary

A Python script extracted 30 JPEG frames from the first 15 seconds of Ring_Barn_20260912_2008.mp4 at 2fps via ffmpeg, then computed MD5 hashes to detect frame freezes. All 30 frames produced unique hashes with no consecutive identical frames, confirming no freeze at the start of the clip.

## Facts
- Source file: /Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_2008.mp4
- 30 frames extracted from first 15 seconds at 2fps using ffmpeg with 160px width scale
- MD5 hashes computed for all 30 frames; all hashes are unique
- No runs of 3+ identical frames detected (no freeze at clip start)
- Exit code 0, no errors

## Concepts
- ffmpeg frame extraction
- video freeze detection
- MD5 frame hashing

## Files
- `/Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_2008.mp4`
- `/tmp/src_2008_first15_%04d.jpg`

_Importance: 4 · Confidence: 1_
