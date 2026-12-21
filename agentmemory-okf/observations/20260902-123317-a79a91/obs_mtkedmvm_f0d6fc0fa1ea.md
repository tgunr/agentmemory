---
type: CommandRun
title: Arabic OCR detection analysis at 4fps
description: Parsed 49 Arabic-script detections from /tmp/tt/ocr_4fps.txt
resource: agentmemory://observation/obs_mtkedmvm_f0d6fc0fa1ea
tags: ["OCR text extraction", "Arabic script Unicode filtering", "Frame-based video OCR analysis", "commandrun"]
timestamp: 2026-09-02T17:56:12.173777+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 4
confidence: 1
---
# Summary

The agent ran a Python script via terminal to parse OCR results from /tmp/tt/ocr_4fps.txt, filtering for Arabic-script text. It identified 49 Arabic detections across frames g_0013 through g_0123, with most at confidence 0.30 and one outlier at 0.50. The top 30 results were printed, showing mixed Arabic/Latin text detections typical of noisy OCR output.

## Facts
- 49 Arabic-script detections found at 4fps using Unicode range 0x0600-0x06FF filter
- Source file: /tmp/tt/ocr_4fps.txt, tab-separated OCR output with fields: filename, x, y, w, h, conf, text
- Highest confidence detection: frame g_0058 conf=0.50 text='SO ٰBEFORE I'
- All other shown detections have conf=0.30
- Frame range spans g_0013 to g_0123
- Output shows top 30 of 49 detections sorted by confidence descending
- Many detections mix Arabic script with Latin characters and Arabic-Indic digits
- Terminal command executed in 22.06 seconds with exit code 0

## Concepts
- OCR text extraction
- Arabic script Unicode filtering
- Frame-based video OCR analysis

## Files
- `/tmp/tt/ocr_4fps.txt`

_Importance: 4 · Confidence: 1_
