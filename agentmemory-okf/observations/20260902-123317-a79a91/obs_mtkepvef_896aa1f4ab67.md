---
type: CommandRun
title: Tesseract fas vs ara OCR confidence comparison on sign crops
description: Ran tesseract TSV on crops2 and zoom2 crop images, comparing Persian (fas) vs Arabic (ara) confidence
resource: agentmemory://observation/obs_mtkepvef_896aa1f4ab67
tags: ["Tesseract OCR", "Arabic/Persian script detection", "OCR confidence comparison", "ACE: fas vs ara 비교", "commandrun"]
timestamp: 2026-09-02T18:05:43.090742+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 5
confidence: 1
---
# Summary

A Python script invoked Tesseract OCR on 18 sign crop images to determine whether Persian (fas) or Arabic (ara) yields higher confidence. Every crop returned zero detected words and zero confidence for both languages, meaning no Arabic or Persian script was recognized in any of the crops. This suggests the crops may not contain Arabic/Persian text, or the preprocessing/psm settings are unsuitable for script detection.

## Facts
- Compared Tesseract OCR confidence for 'fas' (Persian) and 'ara' (Arabic) language models on every sign crop
- Scanned 18 crops: 10 from crops2/ (c00-c09) and 8 from zoom2/ (crop_h_t157-t162)
- All crops returned 0 words and 0.0 confidence for both fas and ara — no Arabic/Persian script detected
- Mean confidence across all crops: fas=0.0, ara=0.0, every crop marked as tie
- Command ran in /tmp/tt with TESSDATA_PREFIX=/tmp/tt, using psm 6 and TSV output mode
- Execution took 29.64 seconds, exit code 0, output 1200 bytes

## Concepts
- Tesseract OCR
- Arabic/Persian script detection
- OCR confidence comparison
- ACE: fas vs ara 비교

## Files
- `/tmp/tt/crops2/*.png`
- `/tmp/tt/zoom2/crop_*.png`

_Importance: 5 · Confidence: 1_
