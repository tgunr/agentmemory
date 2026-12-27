---
type: CommandRun
title: Batch OCR comparison across 6 frames (fas/ara Tesseract + custom ocr)
description: Frames f_0102, f_0047, f_0103, f_0108, f_0109, f_0104 processed in /tmp/tt
resource: agentmemory://observation/obs_mtkegzll_4c35ce4e62e7
tags: ["OCR", "Tesseract", "Farsi (fas)", "Arabic (ara)", "frame processing", "Persian OCR", "commandrun"]
timestamp: 2026-09-02T17:58:48.630160+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 4
confidence: 1
---
# Summary

Batch OCR was run over six frames using both a custom ocr binary (vertical-text filter) and Tesseract in Farsi and Arabic modes. No vertical text segments were detected, while Tesseract outputs were noisy but contained consistent numeric tokens across frames, useful for later comparison/translation.

## Facts
- Custom ./ocr produced no V detections (V: empty) for f_0047, f_0103, f_0104; f_0102 had no V lines shown
- Tesseract run with TESSDATA_PREFIX=/tmp/tt, -l fas and -l ara, --psm 11 for each frame
- Outputs saved to tf_<n>.txt (Farsi) and ta_<n>.txt (Arabic) per frame
- Recognized text is noisy mix of digits and Persian/Arabic script; recurring tokens include 051ز, 003135, 07027/935, 22109, 13696, 710605, 81077, 1/2, 50000, 50051, 901161001601, 200, 20122109
- Command completed successfully in 28.66s, exit code 0

## Concepts
- OCR
- Tesseract
- Farsi (fas)
- Arabic (ara)
- frame processing
- Persian OCR

## Files
- `frames/f_0102.png`
- `frames/f_0047.png`
- `frames/f_0103.png`
- `frames/f_0108.png`
- `frames/f_0109.png`
- `frames/f_0104.png`

_Importance: 4 · Confidence: 1_
