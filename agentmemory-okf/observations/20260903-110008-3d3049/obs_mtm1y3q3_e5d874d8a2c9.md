---
type: CommandRun
title: OCR of cropped menubar region produced garbled text
description: Terminal ran Pillow image preprocessing and Tesseract PSM 7 on a menu-bar crop.
resource: agentmemory://observation/obs_mtm1y3q3_e5d874d8a2c9
tags: ["Tesseract OCR", "Python Pillow", "ImageOps autocontrast", "screen scaling", "menubar OCR", "commandrun"]
timestamp: 2026-09-03T21:43:44.471517+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 3
confidence: 1
---
# Summary

The command preprocessed a small menu-bar crop from a scaled screen image and ran Tesseract single-line OCR. The result was a short garbled string, suggesting the crop may need adjustment or the UI text is noisy.

## Facts
- Opened /tmp/menubar2.png and reported size 1920x540, treated as a scaled representation of a 5120x1440 screen.
- Computed crop bounds at scale 1920/5120: x0=1444, y0=0, x1=1492, y1=9; expanded crop to (1439,0,1497,11).
- Converted the crop to grayscale, applied autocontrast, resized 12x with LANCZOS, and saved /tmp/kilo_crop4.png.
- Ran tesseract /tmp/kilo_crop4.png as kilo_crop_ocr4 with --psm 7 and printed the result; exit code was 0 with no error.
- OCR output was exactly: Khe Usepe Meter 6

## Concepts
- Tesseract OCR
- Python Pillow
- ImageOps autocontrast
- screen scaling
- menubar OCR

## Files
- `/tmp/menubar2.png`
- `/tmp/kilo_crop4.png`
- `/tmp/kilo_crop_ocr4.txt`

_Importance: 3 · Confidence: 1_
