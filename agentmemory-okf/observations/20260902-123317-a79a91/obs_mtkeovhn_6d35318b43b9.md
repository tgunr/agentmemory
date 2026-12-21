---
type: CommandRun
title: OCR batch processing of h264 crop images
description: Ran custom ./ocr and tesseract (fas/ara) on crop_h_t157-162.png in /tmp/tt/zoom2/
resource: agentmemory://observation/obs_mtkeovhn_6d35318b43b9
tags: ["OCR", "tesseract", "پارسی / Persian language OCR", "العربية / Arabic language OCR", "h264 crop image processing", "commandrun"]
timestamp: 2026-09-02T18:04:56.548867+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 4
confidence: 1
---
# Summary

Executed a shell loop to OCR six higher-bitrate h264 crop images using both a custom ./ocr binary and tesseract with Persian and Arabic language models. Results were mostly sparse or noisy, suggesting low OCR confidence on these crop frames. The command completed successfully in about 26 seconds.

## Facts
- Command looped over /tmp/tt/zoom2/crop_*.png files (t157 through t162)
- Used ./ocr tool and tesseract with --psm 7 for Persian (fas) and Arabic (ara)
- TESSDATA_PREFIX set to /tmp/tt
- Most OCR results were empty or contained partial/garbled characters
- Notable outputs: crop_h_t157 TESS-fas="۱ ", crop_h_t159 TESS-fas="۱ ۳ ) 2 ٍ ّ 3 ", crop_h_t161 TESS-fas="الا "
- Exit code 0, duration 26.42 seconds, 423 bytes output captured

## Concepts
- OCR
- tesseract
- پارسی / Persian language OCR
- العربية / Arabic language OCR
- h264 crop image processing

## Files
- `/tmp/tt/zoom2/crop_h_t157.png`
- `/tmp/tt/zoom2/crop_h_t158.png`
- `/tmp/tt/zoom2/crop_h_t159.png`
- `/tmp/tt/zoom2/crop_h_t160.png`
- `/tmp/tt/zoom2/crop_h_t161.png`
- `/tmp/tt/zoom2/crop_h_t162.png`

_Importance: 4 · Confidence: 1_
