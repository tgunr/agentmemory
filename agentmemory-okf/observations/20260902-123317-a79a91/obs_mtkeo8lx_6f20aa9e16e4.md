---
type: CommandRun
title: Download TikTok video and extract enhanced frame crops
description: Executed shell pipeline via hermes_tools.terminal with 590s timeout
resource: agentmemory://observation/obs_mtkeo8lx_6f20aa9e16e4
tags: ["yt-dlp", "ffmpeg frame extraction", "PIL/Pillow image processing", "TikTok video download", "commandrun"]
timestamp: 2026-09-02T18:04:26.898117+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 5
confidence: 1
---
# Summary

Downloaded a TikTok video at 540p H.264 using yt-dlp with Chrome impersonation, then verified 576x1024 resolution via ffprobe. Six frames were extracted at timestamps 157-162, cropped to a zoom region, upscaled 10x, and enhanced with contrast and sharpness filters using PIL/Pillow. All output images were saved to the zoom2/ directory under /tmp/tt.

## Facts
- Downloaded TikTok video https://www.tiktok.com/@mohs3njohari/video/7677615492986703122 using yt-dlp with --impersonate chrome and format h264_540p_1182454-1 to /tmp/tt/video_h264.mp4 (35.56 MiB)
- ffprobe reported video dimensions 576x1024
- Extracted one frame each at seconds 157 through 162 into zoom2/ as h_t{t}.png
- Cropped normalized region x=0.66-0.92, y=0.50-0.62, resized 10x with LANCZOS, enhanced contrast 1.6x and sharpness 2.0x, saved as crop_*.png
- Command completed successfully in 27.07 seconds with exit code 0

## Concepts
- yt-dlp
- ffmpeg frame extraction
- PIL/Pillow image processing
- TikTok video download

## Files
- `/tmp/tt/video_h264.mp4`
- `/tmp/tt/zoom2/`

_Importance: 5 · Confidence: 1_
