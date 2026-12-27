---
type: CommandRun
title: Swift OCR batch compiled and run on two video frames
description: Compiled ocr_batch.swift with swiftc -O and processed f_0090.png and f_0100.png
resource: agentmemory://observation/obs_mtkdxiqq_5b3b346cbcaf
tags: ["OCR", "Swift batch processing", "Persian text detection", "영어 OCR", "commandrun"]
timestamp: 2026-09-02T17:43:40.318400+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 5
confidence: 1
---
# Summary

A Swift OCR batch tool was compiled with optimizations and run on two extracted video frames. It produced per-line text detections with bounding boxes and confidence scores, successfully recognizing both English subtitles and Persian/Arabic script. The run took roughly 32.5 seconds of wall time.

## Facts
- Compiled: swiftc -O ocr_batch.swift -o ocr_batch
- Processed frames/f_0090.png and frames/f_0100.png
- Output format: filename \t x \t y \t w \t h \t confidence \t detected text
- Detected text includes English captions and Persian/Arabic script (e.g., "تفق", "PRODUCE CONTENT", "KAQ QOOW")
- Execution time: real 0m32.579s, user 0m3.706s, sys 0m0.132s
- Exit code 0, output 1588 bytes, not truncated

## Concepts
- OCR
- Swift batch processing
- Persian text detection
- 영어 OCR

## Files
- `ocr_batch.swift`
- `frames/f_0090.png`
- `frames/f_0100.png`

_Importance: 5 · Confidence: 1_
