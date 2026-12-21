---
type: CommandRun
title: Extracted 28 video frames and ran batch OCR
description: Frame sampling at scene cuts and segment midpoints from video.mp4
resource: agentmemory://observation/obs_mtkej16l_7f929119ce31
tags: ["ffmpeg frame extraction", "batch OCR processing", "video frame sampling", "commandrun"]
timestamp: 2026-09-02T18:00:23.993569+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 4
confidence: 1
---
# Summary

Extracted 28 frames from video.mp4 at specified scene-cut and midpoint timestamps using ffmpeg, then processed them through a batch OCR script. The OCR output produced 363 lines of text saved to scenes_ocr.txt in /tmp/tt/scenes/.

## Facts
- Ran ffmpeg to extract 1 frame each from video.mp4 at 28 timestamps: 5, 30, 60, 90, 100, 105, 110, 115, 120, 125, 128, 132, 140, 148, 154, 158, 162, 165, 170, 180, 190, 200, 210, 220, 224, 230, 240, 248
- Frames saved to /tmp/tt/scenes/s_t{t}.png; ls scenes | wc -l returned 28
- Ran ./ocr_batch scenes/*.png > scenes_ocr.txt; output file has 363 lines
- Command completed successfully with exit_code 0 in 29.99 seconds

## Concepts
- ffmpeg frame extraction
- batch OCR processing
- video frame sampling

## Files
- `/tmp/tt/video.mp4`
- `/tmp/tt/scenes/`
- `/tmp/tt/scenes/scenes_ocr.txt`

_Importance: 4 · Confidence: 1_
