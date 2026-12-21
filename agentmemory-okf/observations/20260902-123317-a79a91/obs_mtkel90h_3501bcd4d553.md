---
type: CommandRun
title: Extracted and enhanced 9 video frame crops around Arabic text 'انحر'
description: Ran ffmpeg + PIL pipeline on /tmp/tt/video.mp4
resource: agentmemory://observation/obs_mtkel90h_3501bcd4d553
tags: ["video frame extraction", "image cropping and enhancement", "PIL", "منطقة النص العربي انحر", "commandrun"]
timestamp: 2026-09-02T18:02:07.454048+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 5
confidence: 1
---
# Summary

The tool ran a bash+Python pipeline that extracted 9 consecutive video frames and processed them to isolate and enhance a region containing Arabic text 'انحر', producing high-contrast zoomed crops ready for further analysis.

## Facts
- Extracted 9 frames from video.mp4 at timestamps 156-164 using ffmpeg into /tmp/tt/zoom/
- Cropped normalized region x: 0.66-0.92, y: 0.50-0.62 around Arabic text 'انحر' on 720x1280 frames
- Resized each crop 8x with LANCZOS, enhanced contrast 1.8x and sharpness 2.5x via PIL
- All 9 enhanced crops saved as crop_z_t{156..164}.png; output: crops ready: 9
- Command completed in 24.36 seconds with exit code 0

## Concepts
- video frame extraction
- image cropping and enhancement
- PIL
- منطقة النص العربي انحر

## Files
- `/tmp/tt/video.mp4`
- `/tmp/tt/zoom/`
- `/tmp/tt/zoom/crop_z_t156.png`
- `/tmp/tt/zoom/crop_z_t164.png`

_Importance: 5 · Confidence: 1_
