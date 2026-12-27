---
type: CommandRun
title: OCR of macOS menu bar top strip produced garbled text
description: Attempted to read the menu bar from a screen capture using Python/PIL cropping and Tesseract OCR.
resource: agentmemory://observation/obs_mtm1vbw5_8594f1bc22e0
tags: ["Tesseract OCR", "Python PIL image cropping", "menu bar extraction", "LANCZOS resizing", "commandrun"]
timestamp: 2026-09-03T21:41:35.089920+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 1
confidence: 1
---
# Summary

The agent tried to extract menu bar text from a 1920-pixel-wide screenshot by cropping the top 14 pixels and upscaling before OCR. Tesseract returned gibberish, so the menu-bar text was not successfully read.

## Facts
- Command ran in /tmp using Python3 and PIL.
- Opened /tmp/menubar_full.png, cropped region (0,0,1920,14), resized 4x with LANCZOS, and saved /tmp/menubar_topstrip.png.
- Ran tesseract /tmp/menubar_topstrip.png /tmp/menubar_ocr2 with --psm 7.
- OCR output was garbled: "G6 wes fie Ct bere View Cortes Accor Winkw Hee heer DQSM EBS eGBoaoatstitiNDnaoawrieomnro BAt*O B CO hI 4H".
- Command exited with code 0 and no error output.

## Concepts
- Tesseract OCR
- Python PIL image cropping
- menu bar extraction
- LANCZOS resizing

## Files
- `/tmp/menubar_full.png`
- `/tmp/menubar_topstrip.png`
- `/tmp/menubar_ocr2.txt`

_Importance: 1 · Confidence: 1_
