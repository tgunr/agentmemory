---
type: CommandRun
title: ffprobe media inspection of two Ring Barn MP4 videos
description: Both videos identical specs: h264 1920x1080 yuv420p 24fps, AAC 16kHz mono
resource: agentmemory://observation/obs_mu1b0yyi_d021ca971bf3
tags: ["ffprobe media inspection", "video metadata", "H.264 encoding", "AAC audio", "Ring barn video", "commandrun"]
timestamp: 2026-09-14T13:54:27.444860+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 3
confidence: 1
---
# Summary

The terminal ran ffprobe against two Ring barn camera recordings to extract video and audio stream metadata. Both files share identical encoding parameters: H.264 1080p at 24fps and AAC mono audio at 16 kHz. This confirms the recordings are uniform and safe to process with matching video/audio pipelines.

## Facts
- Ring_Barn_20260912_1221.mp4: video codec h264, width 1920, height 1080, pix_fmt yuv420p, r_frame_rate 24/1
- Ring_Barn_20260912_1221.mp4: audio codec aac, sample_rate 16000, channels 1 (mono)
- Ring_Barn_20260913_1525.mp4: video codec h264, width 1920, height 1080, pix_fmt yuv420p, r_frame_rate 24/1
- Ring_Barn_20260913_1525.mp4: audio codec aac, sample_rate 16000, channels 1 (mono)
- Both ffprobe commands exited with code 0 and no errors

## Concepts
- ffprobe media inspection
- video metadata
- H.264 encoding
- AAC audio
- Ring barn video

## Files
- `/Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_1221.mp4`
- `/Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260913_1525.mp4`

_Importance: 3 · Confidence: 1_
