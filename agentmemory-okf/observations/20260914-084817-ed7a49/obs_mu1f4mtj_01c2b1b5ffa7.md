---
type: CommandRun
title: Batch-clean frozen frames from 42 barn surveillance videos
description: ffmpeg stream-copy cuts on 9 videos; 33 copied unchanged; concat list written
resource: agentmemory://observation/obs_mu1f4mtj_01c2b1b5ffa7
tags: ["ffmpeg stream copy editing", "video freeze-frame removal", "batch video processing", "commandrun"]
timestamp: 2026-09-14T15:49:16.803337+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 5
confidence: 1
---
# Summary

A Python script processed all 42 barn MP4s: for 9 videos with detected frozen-frame intervals it segmented and concatenated only the non-frozen portions using ffmpeg stream copy, while the remaining 33 were copied verbatim. A final concat manifest was written to /tmp/barn_clean_concat.txt for downstream assembly.

## Facts
- Source directory: /Users/davec/Downloads/Evection/Barn Video (42 .mp4 files)
- Output directory: /tmp/barn_clean; concat list: /tmp/barn_clean_concat.txt (42 entries)
- 9 videos had frozen sections cut: 1221, 1939, 1956, 2217 (09-12); 1004, 1007, 1009, 1307, 1338 (09-13)
- Freeze timestamps derived from frame numbers at 2fps (0.5s/frame); ffmpeg used -c copy stream copy
- 33 videos with no freezes copied unchanged
- Exit code 0; no segment failures reported

## Concepts
- ffmpeg stream copy editing
- video freeze-frame removal
- batch video processing

## Files
- `/tmp/barn_clean_concat.txt`

_Importance: 5 · Confidence: 1_
