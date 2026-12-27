---
type: CommandRun
title: OCR of menubar screenshot crop
description: Python/PIL crop from /tmp/menubar_full.png then Tesseract psm 7
resource: agentmemory://observation/obs_mtm1wygq_0da57f3671bf
tags: ["Python PIL image cropping", "Tesseract OCR", "menu bar screenshot", "commandrun"]
timestamp: 2026-09-03T21:42:50.998218+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 3
confidence: 1
---
# Summary

A terminal script used Python/PIL to crop a region from a screenshot of a menu bar and upscale it for Tesseract OCR. The OCR output was garbled, indicating the crop or resolution was insufficient for reliable text recognition.

## Facts
- Image /tmp/menubar_full.png dimensions are 1920x540 pixels.
- Scale computed as width/5120, yielding x=1444 for target coordinate 3853.
- Crop saved as /tmp/kilo_crop.png, resized 10x with LANCZOS.
- Tesseract OCR with --psm 7 returned garbled text: "nein DQM BOs 6 B".
- Command exit code 0.

## Concepts
- Python PIL image cropping
- Tesseract OCR
- menu bar screenshot

## Files
- `/tmp/menubar_full.png`
- `/tmp/kilo_crop.png`
- `/tmp/kilo_crop_ocr.txt`

_Importance: 3 · Confidence: 1_
