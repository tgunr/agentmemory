---
type: CommandRun
title: OCR menu-bar crop with Tesseract (garbled output)
description: Terminal command cropped and upscaled a thin screenshot strip, then ran two Tesseract page-segmentation modes.
resource: agentmemory://observation/obs_mtm1xg12_c3b85fba30b6
tags: ["Tesseract OCR", "PIL image cropping", "image upscaling", "menu bar screenshot", "page segmentation mode", "commandrun"]
timestamp: 2026-09-03T21:43:13.762483+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 3
confidence: 1
---
# Summary

A terminal command cropped a thin horizontal strip from /tmp/menubar2.png around a 3853/5120 x-position, upscaled it 12x, and ran Tesseract in two page-segmentation modes. Both OCR passes returned the same garbled line, indicating the menu-bar text was not reliably recognized from this crop.

## Facts
- The command opened /tmp/menubar2.png, computed scale = image width / 5120, and selected x = int(3853 * scale).
- It cropped the region from x-40 to x+200 and y=0 to 14, converted to grayscale, applied autocontrast, and resized 12x with LANCZOS to /tmp/kilo_crop3.png.
- The resized crop printed dimensions as 2880x168, implying a 240x14 source crop.
- Tesseract was run with --psm 7 and --psm 6 on /tmp/kilo_crop3.png; both produced the identical garbled line: ‘hieeveer SS vw HH 46 é€ G@ DO.
- The command exited with code 0 and no stderr; OCR text was saved to /tmp/kilo_crop_ocr3.txt and /tmp/kilo_crop_ocr3b.txt.

## Concepts
- Tesseract OCR
- PIL image cropping
- image upscaling
- menu bar screenshot
- page segmentation mode

## Files
- `/tmp/menubar2.png`
- `/tmp/kilo_crop3.png`
- `/tmp/kilo_crop_ocr3.txt`
- `/tmp/kilo_crop_ocr3b.txt`

_Importance: 3 · Confidence: 1_
