---
type: CommandRun
title: OCR comparison on juice-sign crops with multiple engines
description: Ran OCR on crops 156-164 using VISION engine and tesseract (fas/ara)
resource: agentmemory://observation/obs_mtkelvvo_310023604e23
tags: ["OCR", "tesseract", "فارسی", "عربية", "image text recognition", "commandrun"]
timestamp: 2026-09-02T18:02:37.088367+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 5
confidence: 1
---
# Summary

A shell loop OCR'd juice-sign crop images comparing three engines. The VISION engine returned mostly empty results while tesseract with Persian and Arabic language models produced partial script output in Persian/Arabic characters across crops t156-t164.

## Facts
- Executed shell loop in /tmp/tt over zoom/crop_*.png images
- Compared three OCR engines: ./ocr (VISION), tesseract fas --psm 7, tesseract ara --psm 7
- Processed crops crop_z_t156 through crop_z_t164
- VISION engine returned mostly empty results
- Tesseract produced partial Persian/Arabic script output on several crops
- Exit code 0, duration 26.15s, 592 bytes output captured

## Concepts
- OCR
- tesseract
- فارسی
- عربية
- image text recognition

## Files
- `/tmp/tt`

_Importance: 5 · Confidence: 1_
