---
type: CommandRun
title: Detected 3 scene changes in video.mp4
description: ffmpeg scene detection run in /tmp/tt with a 0.30 scene threshold
resource: agentmemory://observation/obs_mtkehoy3_62d25413bc95
tags: ["ffmpeg scene detection", "video segmentation", "scene score threshold", "PTS timestamps", "commandrun"]
timestamp: 2026-09-02T17:59:21.477455+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 2
confidence: 1
---
# Summary

A script executed ffmpeg scene detection on /tmp/tt/video.mp4 using a scene threshold of 0.30 and extracted timestamps from the metadata log. Three scene-change points were returned, which can support video trimming or segmentation.

## Facts
- Command ran ffmpeg on /tmp/tt/video.mp4 using select='gt(scene,0.30)' and metadata=print, writing logs to /tmp/tt/scenedetect.log.
- Output was filtered with grep for pts_time and limited to the first 60 matches.
- Detected scene-change timestamps were 128.054284, 154.059565, and 165.324063 seconds.
- The command exited with code 0 and completed in 24.49 seconds.

## Concepts
- ffmpeg scene detection
- video segmentation
- scene score threshold
- PTS timestamps

## Files
- `/tmp/tt/video.mp4`
- `/tmp/tt/scenedetect.log`

_Importance: 2 · Confidence: 1_
