---
type: CommandRun
title: OCR extraction for Farsi and Arabic crops
description: Running Tesseract OCR on PNG image crops
resource: agentmemory://observation/obs_mtke66y1_a8dcc3d1a1fc
tags: ["OCR", "Tesseract", "Farsi (FAS)", "Arabic (ARA)", "image processing", "commandrun"]
timestamp: 2026-09-02T17:50:24.934577+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 4
confidence: 1
---
# Summary

The agent executed a shell script via Python to perform OCR on a series of image crops. This was done to extract and compare Farsi (FAS) and Arabic (ARA) text content from the images, likely for data validation or dataset preparation.

## Facts
- Used Tesseract with languages 'fas' (Farsi) and 'ara' (Arabic)
- Processed multiple image files from /tmp/tt/crops/
- TESSDATA_PREFIX set to /tmp/tt
- Output includes text snippets for each filename to evaluate OCR accuracy

## Concepts
- OCR
- Tesseract
- Farsi (FAS)
- Arabic (ARA)
- image processing

## Files
- `/tmp/tt/crops/`

_Importance: 4 · Confidence: 1_
