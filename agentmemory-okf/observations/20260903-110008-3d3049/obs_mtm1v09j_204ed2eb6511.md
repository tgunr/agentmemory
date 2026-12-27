---
type: CommandRun
title: OCR of menu bar crop with Tesseract
description: Post-tool terminal command in /tmp
resource: agentmemory://observation/obs_mtm1v09j_204ed2eb6511
tags: ["Tesseract OCR", "menu bar", "--psm 7", "commandrun"]
timestamp: 2026-09-03T21:41:20.019269+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 3
confidence: 1
---
# Summary

The agent ran Tesseract OCR on a cropped menu-bar image using single-line page segmentation. The produced text was noisy and incomplete, suggesting the crop or OCR settings may need adjustment for reliable menu-bar extraction.

## Facts
- Ran tesseract menubar_crop.png menubar_ocr --psm 7 after cd /tmp
- OCR text output was: 1 — = a | No Message Seino | a eee —§—= a
- Command exited with code 0 and no error output

## Concepts
- Tesseract OCR
- menu bar
- --psm 7

## Files
- `/tmp/menubar_crop.png`
- `/tmp/menubar_ocr.txt`

_Importance: 3 · Confidence: 1_
