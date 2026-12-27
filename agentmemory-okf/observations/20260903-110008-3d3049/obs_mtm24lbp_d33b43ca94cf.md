---
type: CommandRun
title: OCR text extraction from screenshot region
description: Terminal command copying a screenshot, cropping/preprocessing with PIL, then running Tesseract OCR
resource: agentmemory://observation/obs_mtm24lbp_d33b43ca94cf
tags: ["OCR", "Tesseract", "PIL image preprocessing", "Kho (tiếng Việt)", "screenshot text extraction", "commandrun"]
timestamp: 2026-09-03T21:48:47.218984+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A terminal command extracted text from a specific region of a screenshot by copying it to /tmp, using PIL to crop, grayscale, autocontrast, and upscale the region, then running Tesseract OCR in single-line mode. The OCR output was "Kho Verge = 6", where "Kho" is a Vietnamese word meaning warehouse/storage.

## Facts
- Source screenshot copied from /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/BTTScreenshots/screenshot_screen_0_1788472119444.png to /tmp/mb3.png
- Python/PIL script crops a scaled region based on reference width 5120.0, around x=3892-3899 and y=0-24 scaled, with 5px horizontal and 2px vertical padding
- Cropped image converted to grayscale, autocontrasted, resized 12x with LANCZOS, saved to /tmp/kilo_crop5.png
- Tesseract OCR run with --psm 7 (single line) on /tmp/kilo_crop5.png, output written to /tmp/kilo_ocr5.txt
- OCR result: "Kho Verge = 6", exit code 0

## Concepts
- OCR
- Tesseract
- PIL image preprocessing
- Kho (tiếng Việt)
- screenshot text extraction

## Files
- `/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/BTTScreenshots/screenshot_screen_0_1788472119444.png`
- `/tmp/mb3.png`
- `/tmp/kilo_crop5.png`
- `/tmp/kilo_ocr5.txt`

_Importance: 5 · Confidence: 1_
