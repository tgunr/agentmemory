---
type: CommandRun
title: Ranked 252 frames by edge sharpness; top 12 identified
description: Python script executed in /tmp/tt to select high-detail frames for OCR
resource: agentmemory://observation/obs_mtkef7u6_78f2e4a60aac
tags: ["image sharpness", "edge detection", "Pillow", "frame ranking", "OCR frame selection", "Python", "commandrun"]
timestamp: 2026-09-02T17:57:25.993798+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 4
confidence: 1
---
# Summary

A Python script ranked all 252 extracted frames by edge sharpness to identify the clearest candidates. f_0102.png scored highest at 42.5, with f_0047.png close behind at 42.3. These results provide a ranked shortlist for the planned OCR processing.

## Facts
- The script ranked 252 frames in /tmp/tt/frames by edge sharpness using Pillow's FIND_EDGES filter and the population standard deviation of edge pixel values.
- Top sharpest frames were f_0102.png (42.5), f_0047.png (42.3), f_0103.png (41.2), f_0108.png (40.1), f_0109.png (39.4), f_0104.png (39.3), f_0101.png (39.3), f_0009.png (38.9), f_0048.png (38.7), f_0082.png (38.6), f_0002.png (38.4), and f_0080.png (38.2).
- The command exited successfully after 56.4 seconds and emitted a Pillow DeprecationWarning that Image.getdata is deprecated and will be removed in Pillow 14; get_flattened_data is the replacement.

## Concepts
- image sharpness
- edge detection
- Pillow
- frame ranking
- OCR frame selection
- Python

## Files
- `/tmp/tt/frames/f_0102.png`
- `/tmp/tt/frames/f_0047.png`
- `/tmp/tt/frames/f_0103.png`

_Importance: 4 · Confidence: 1_
