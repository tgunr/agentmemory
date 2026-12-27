---
type: CommandRun
title: ffprobe analysis of Ring Barn video
description: Video stream metadata extraction via terminal
resource: agentmemory://observation/obs_mu1bbm1t_5a35db8397f8
tags: ["ffprobe", "video metadata", "frame rate analysis", "commandrun"]
timestamp: 2026-09-14T14:02:43.885961+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 5
confidence: 1
---
# Summary

ffprobe was run on a video file to extract stream metadata including frame count, duration, and average frame rate. The video is approximately 258 seconds long with 5784 frames at a calculated average frame rate of about 22.38 fps. This data confirms the video's temporal properties for downstream processing.

## Facts
- Command: ffprobe -v quiet -select_streams v:0 -count_frames -show_entries stream=nb_read_frames,duration,avg_frame_rate -of default=noprint_wrappers=1
- File: /Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_2008.mp4
- avg_frame_rate=5784000/258397
- duration=258.397000 seconds
- nb_read_frames=5784
- Exit code: 0

## Concepts
- ffprobe
- video metadata
- frame rate analysis

## Files
- `/Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_2008.mp4`

_Importance: 5 · Confidence: 1_
