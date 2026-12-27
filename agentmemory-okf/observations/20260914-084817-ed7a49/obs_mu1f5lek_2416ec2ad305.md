---
type: CommandRun
title: Detected freeze frames in Barn video clips
description: Post-cut frame analysis across 9 source clips and 14 offsets
resource: agentmemory://observation/obs_mu1f5lek_2416ec2ad305
tags: ["ffmpeg freeze detection", "MD5 frame hashing", "ffprobe duration probing", "video timeline stitching", "commandrun"]
timestamp: 2026-09-14T15:50:01.623277+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 5
confidence: 1
---
# Summary

The script reassembled cleaned Barn video segments and probed 14 timestamps in 9 original files for repeated frames. Every checked offset showed freeze artifacts, with 1 to 9 frozen frames out of 10 sampled, so the source clips require targeted repair or replacement before final assembly.

## Facts
- Built a 42-entry timeline from /tmp/barn_clean_concat.txt; total stitched duration was 2919.3s (48.7 min).
- Command exited with code 0.
- Checked /tmp/barn_clean source clips using 5-second ffmpeg extracts at fps=2 and scale=160:-1, then compared MD5 hashes of sampled frames.
- All direct source clip checks post-cut showed freeze frames; no OK results were reported.
- Ring_Barn_20260912_1221.mp4 @ 56.5s: FREEZE 7 frames (3/10); @ 60.0s: FREEZE 8 frames (2/10).
- Ring_Barn_20260912_1939.mp4 @ 24.0s: FREEZE 3 frames (7/10).
- Ring_Barn_20260912_1956.mp4 @ 126.5s: FREEZE 3 frames (7/10); @ 166.5s: FREEZE 3 frames (7/10).
- Ring_Barn_20260912_2217.mp4 @ 10.5s: FREEZE 9 frames (1/10).
- Ring_Barn_20260913_1004.mp4 @ 29.0s: FREEZE 8 frames (2/10).
- Ring_Barn_20260913_1007.mp4 @ 14.0s: FREEZE 7 frames (3/10); @ 16.5s: FREEZE 3 frames (7/10); @ 21.0s: FREEZE 4 frames (6/10); @ 41.5s: FREEZE 7 frames (3/10).
- Ring_Barn_20260913_1009.mp4 @ 44.5s: FREEZE 5 frames (5/10).
- Ring_Barn_20260913_1307.mp4 @ 27.0s: FREEZE 8 frames (2/10).
- Ring_Barn_20260913_1338.mp4 @ 17.5s: FREEZE 8 frames (2/10).

## Concepts
- ffmpeg freeze detection
- MD5 frame hashing
- ffprobe duration probing
- video timeline stitching

## Files
- `/tmp/barn_clean_concat.txt`
- `/tmp/barn_clean`
- `/Users/davec/Downloads/Evection/Barn Video`

_Importance: 5 · Confidence: 1_
