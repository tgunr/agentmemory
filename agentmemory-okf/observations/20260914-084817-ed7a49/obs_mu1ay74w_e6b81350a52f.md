---
type: CommandRun
title: Tesseract OCR failed on barn frame crops
description: Three bottom-right regions from Ring_Barn_20260912_1221.jpg tested with multiple PSM modes
resource: agentmemory://observation/obs_mu1ay74w_e6b81350a52f
tags: ["OCR", "Tesseract", "PIL image cropping", "commandrun"]
timestamp: 2026-09-14T13:52:18.077491+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 4
confidence: 1
---
# Summary

The command cropped progressively smaller bottom-right areas of the barn frame and ran Tesseract OCR across four page segmentation modes. All OCR attempts failed with CalledProcessError, so no text was recovered from the sampled regions.

## Facts
- Source image was /tmp/barn_frames/Ring_Barn_20260912_1221.jpg
- Created /tmp/barn_probe_0.png as a 500x150 crop
- Created /tmp/barn_probe_1.png as a 400x100 crop
- Created /tmp/barn_probe_2.png as a 300x80 crop
- Tesseract was invoked with --psm 3, 6, 7, and 11 for each crop
- Every invocation raised CalledProcessError and returned no OCR text

## Concepts
- OCR
- Tesseract
- PIL image cropping

## Files
- `/tmp/barn_frames/Ring_Barn_20260912_1221.jpg`
- `/tmp/barn_probe_0.png`
- `/tmp/barn_probe_1.png`
- `/tmp/barn_probe_2.png`

_Importance: 4 · Confidence: 1_
