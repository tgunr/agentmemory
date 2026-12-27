---
type: CommandRun
title: Sample 1956 clip frames for static scenes
description: Extracted 100 frames at 2fps over first 50s; all hashes unique
resource: agentmemory://observation/obs_mu1cth0o_b408731cea78
tags: ["ffmpeg frame extraction", "video deduplication", "MD5 hashing", "commandrun"]
timestamp: 2026-09-14T14:44:36.835386+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 5
confidence: 1
---
# Summary

The 1956 clip was sampled at 2fps for 50 seconds and every extracted frame had a distinct MD5 hash. This indicates the first 50 seconds contain continuous camera motion or changing content rather than static held shots.

## Facts
- Source video: /Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_1956.mp4
- ffmpeg extracted frames with fps=2 and scale=160:-1 for the first 50 seconds
- 100 frames were produced and all 100 MD5 hashes were unique
- No consecutive frames shared the same hash, so no obvious still sections in the sampled range

## Concepts
- ffmpeg frame extraction
- video deduplication
- MD5 hashing

## Files
- `/Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_1956.mp4`

_Importance: 5 · Confidence: 1_
