---
type: CommandRun
title: Batch OCR of barn video frame lower-right region
description: Extracts timestamp-like text from cropped ROI of each frame
resource: agentmemory://observation/obs_mu1awthy_7e5688efd4c8
tags: ["OCR preprocessing", "tesseract", "batch image processing", "PIL ImageEnhance", "commandrun"]
timestamp: 2026-09-14T13:51:13.747744+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 4
confidence: 1
---
# Summary

A Python script batch-processed barn video frames by cropping the lower-right region, applying contrast/sharpen preprocessing, and running tesseract OCR with a numeric/punctuation whitelist. Results were saved to /tmp/barn_ocr_lr.txt for downstream timestamp extraction.

## Facts
- Reads frame list from /tmp/barn_concat_list.txt
- Source frames located in /tmp/barn_frames/{base}.jpg
- Crops region (1580, 930, 1920, 1050) from each frame
- Preprocessing: grayscale, contrast enhance 4.0, sharpen
- Saves preprocessed PNGs to /tmp/barn_pre/{base}.png
- OCR via tesseract with --psm 7 and char whitelist "0123456789/:- "
- Writes results to /tmp/barn_ocr_lr.txt as filename-tab-text lines
- Exit code 0, output "OCR complete"

## Concepts
- OCR preprocessing
- tesseract
- batch image processing
- PIL ImageEnhance

## Files
- `/tmp/barn_concat_list.txt`
- `/tmp/barn_frames`
- `/tmp/barn_pre`
- `/tmp/barn_ocr_lr.txt`

_Importance: 4 · Confidence: 1_
