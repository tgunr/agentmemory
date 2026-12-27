---
type: CommandRun
title: Batch cropped frame extraction from Barn Video MP4s
description: Extracted one cropped frame per video from concat list using ffmpeg
resource: agentmemory://observation/obs_mu1av51x_3eec1faf2b6d
tags: ["ffmpeg frame extraction", "video cropping", "batch processing", "PNG output", "commandrun"]
timestamp: 2026-09-14T13:49:55.409807+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 4
confidence: 1
---
# Summary

A bash loop iterated over MP4 filenames listed in /tmp/barn_concat_list.txt, extracting a single frame from each source video in /Users/davec/Downloads/Evection/Barn Video/ and applying a 400x120 pixel crop at offset 1520,900. The resulting frames were saved as PNG files to /tmp/barn_frames_crop/. The operation finished successfully with exit code 0.

## Facts
- Created output directory /tmp/barn_frames_crop
- Read input filenames from /tmp/barn_concat_list.txt
- Source videos located in /Users/davec/Downloads/Evection/Barn Video/
- Used ffmpeg -frames:v 1 with crop filter crop=400:120:1520:900
- Saved one PNG per video to /tmp/barn_frames_crop/ named after source file
- Command completed successfully with exit code 0 and output "All cropped"

## Concepts
- ffmpeg frame extraction
- video cropping
- batch processing
- PNG output

## Files
- `/tmp/barn_concat_list.txt`
- `/tmp/barn_frames_crop/`
- `/Users/davec/Downloads/Evection/Barn Video/`

_Importance: 4 · Confidence: 1_
