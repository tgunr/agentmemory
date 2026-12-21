---
type: CommandRun
title: ffmpeg scene detection on /tmp/tt/video.mp4
description: Extract scene cut timestamps using ffmpeg select filter with threshold 0.12
resource: agentmemory://observation/obs_mtkeib9b_1bdfe7a80a39
tags: ["ffmpeg scene detection", "select filter gt(scene, threshold)", "pts_time timestamps", "video segmentation", "commandrun"]
timestamp: 2026-09-02T17:59:50.394746+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 5
confidence: 1
---
# Summary

Scene detection was run on /tmp/tt/video.mp4 to find cut points for video editing, using a lowered scene threshold of 0.12 for more cuts. The resulting timestamps 109, 128, 154, 165, and 224 seconds were extracted and can be used to segment the video.

## Facts
- Ran ffmpeg scene detection in /tmp/tt on video.mp4 using select='gt(scene,0.12)' with metadata=print, output suppressed via -f null -
- Detected scene change timestamps (seconds): 109, 128, 154, 165, 224
- Log written to /tmp/tt/scenedetect2.log; grep/awk extracted pts_time values and printed space-separated
- Command completed with exit_code 0 in 25.58 seconds

## Concepts
- ffmpeg scene detection
- select filter gt(scene, threshold)
- pts_time timestamps
- video segmentation

## Files
- `/tmp/tt/video.mp4`
- `/tmp/tt/scenedetect2.log`

_Importance: 5 · Confidence: 1_
