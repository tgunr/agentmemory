---
type: CommandRun
title: Investigate freeze in 1956 source clip at stitched 23:50-24:50
description: Video freeze diagnosis for Ring_Barn_20260912_1956.mp4
resource: agentmemory://observation/obs_mu1bgt60_d5f0095b32f8
tags: ["video freeze detection", "ffmpeg frame extraction", "ffprobe duration probe", "MD5 frame hash comparison", "stitched timeline offset mapping", "commandrun"]
timestamp: 2026-09-14T14:06:46.433765+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 5
confidence: 1
---
# Summary

Ran a Python diagnostic script using ffprobe and ffmpeg to check whether the reported video freeze at stitched time 23:50-24:50 exists in the 1956 source clip. Frames were extracted and compared by MD5 hash; no runs of 4+ identical frames were found, suggesting the freeze occurs at a clip boundary rather than within the source footage.

## Facts
- Source clip: /Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_1956.mp4, duration 719.4s
- Stitched time 23:50-24:50 maps to source offsets ~193.9s-253.9s (clip starts at 1236.1s in stitched timeline)
- Extracted 120 frames at 2fps from source offset 193s for 60s using ffmpeg fps=2,scale=160:-1
- Compared consecutive frame MD5 hashes to detect freezes of 4+ identical frames
- No freezes detected in source clip at that offset; freeze may be at a clip boundary

## Concepts
- video freeze detection
- ffmpeg frame extraction
- ffprobe duration probe
- MD5 frame hash comparison
- stitched timeline offset mapping

## Files
- `/Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_1956.mp4`
- `/tmp/barn_concat_list.txt`
- `/tmp/src_1956_freeze_%04d.jpg`

_Importance: 5 · Confidence: 1_
