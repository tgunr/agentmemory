---
type: CommandRun
title: OCR attempts on barn frame lower-right regions failed
description: Python script cropped three lower-right regions from Ring_Barn_20260912_1221.jpg and ran Tesseract with multiple page segmentation modes.
resource: agentmemory://observation/obs_mu1axtx0_65bbd048e499
tags: ["Python PIL image cropping", "Tesseract OCR", "page segmentation modes", "commandrun"]
timestamp: 2026-09-14T13:52:00.941041+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 2
confidence: 1
---
# Summary

An OCR troubleshooting script tried several lower-right crops and Tesseract configurations on a barn frame image. Every attempt failed, indicating the issue is likely Tesseract invocation/input handling rather than a single bad crop or segmentation mode.

## Facts
- Source image: /tmp/barn_frames/Ring_Barn_20260912_1221.jpg.
- Crops tested: lower-right regions near right edge and bottom, with boxes (w-500,h-150,w,h), (w-600,h-200,w,h), and (w-400,h-100,w,h).
- Tesseract was run with --psm 3, 6, 7, and 11 on each crop; all 12 attempts returned exit code 1 and produced no OCR text.
- Cropped test images were saved as /tmp/barn_crop_test_0.png through /tmp/barn_crop_test_2.png.

## Concepts
- Python PIL image cropping
- Tesseract OCR
- page segmentation modes

## Files
- `/tmp/barn_frames/Ring_Barn_20260912_1221.jpg`
- `/tmp/barn_crop_test_0.png`
- `/tmp/barn_crop_test_1.png`
- `/tmp/barn_crop_test_2.png`

_Importance: 2 · Confidence: 1_
