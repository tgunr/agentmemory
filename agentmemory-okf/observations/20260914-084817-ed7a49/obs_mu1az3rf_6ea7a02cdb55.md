---
type: CommandRun
title: Extract cropped frame via ffmpeg
description: Processing video to extract a specific region as a PPM image
resource: agentmemory://observation/obs_mu1az3rf_6ea7a02cdb55
tags: ["ffmpeg crop filter", "image extraction", "Netpbm format", "video processing", "commandrun"]
timestamp: 2026-09-14T13:53:00.358262+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 3
confidence: 1
---
# Summary

The command successfully extracted a single cropped frame from the Barn video using ffmpeg. The output was verified as a valid Netpbm ppm image with the expected dimensions.

## Facts
- Input file: /Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_1221.mp4
- Crop parameters: 340x110 at offset 1580:930
- Output file: /tmp/barn_ffmpeg_crop.ppm (Netpbm image, 340x110, rawbits)
- ffmpeg issued a warning regarding missing image sequence pattern, but successfully wrote the single frame

## Concepts
- ffmpeg crop filter
- image extraction
- Netpbm format
- video processing

## Files
- `/Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_1221.mp4`
- `/tmp/barn_ffmpeg_crop.ppm`

_Importance: 3 · Confidence: 1_
