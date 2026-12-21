---
type: CommandRun
title: FFmpeg frame extraction from barn video
description: Extracted single frames at 42s, 43s, 44s from Ring_Barn_20260912_2008.mp4
resource: agentmemory://observation/obs_mu1bb27t_db855aa1734c
tags: ["ffmpeg", "video frame extraction", "image2 muxer", "H.264", "MJPEG", "commandrun"]
timestamp: 2026-09-14T14:02:18.222891+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 5
confidence: 1
---
# Summary

Ran three chained ffmpeg commands to extract single frames at timestamps 00:00:42, 00:00:43, and 00:00:44 from a 4:19 H.264/AAC barn surveillance video, then list the resulting JPEGs. FFmpeg emitted image2 muxer warnings that the output filenames lack a sequence pattern and suggested -update for single-image writes, though the first frame was still encoded successfully as MJPEG at 1920x1080. The terminal output was truncated before showing the final ls -l listing or completion of the second and third extractions.

## Facts
- ffmpeg version 8.0.1 built with Apple clang 17.0.0 on macOS
- Input video: /Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_2008.mp4, duration 00:04:19.16, bitrate 2057 kb/s
- Video stream: h264 High, yuv420p, 1920x1080, 1989 kb/s, 22.38 fps; Audio: aac LC, 16000 Hz mono, 68 kb/s
- Commands attempted to write single JPEG frames to /tmp/ring_2008_t42.jpg, /tmp/ring_2008_t43.jpg, /tmp/ring_2008_t44.jpg using -ss and -frames:v 1
- image2 muxer warned filenames lack image sequence pattern; recommended -update option for single images
- First frame output succeeded: frame=1, q=7.2, output video 107KiB as MJPEG
- Terminal output truncated; ls -l results and remaining ffmpeg commands not visible

## Concepts
- ffmpeg
- video frame extraction
- image2 muxer
- H.264
- MJPEG

## Files
- `/Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_2008.mp4`
- `/tmp/ring_2008_t42.jpg`
- `/tmp/ring_2008_t43.jpg`
- `/tmp/ring_2008_t44.jpg`

_Importance: 5 · Confidence: 1_
