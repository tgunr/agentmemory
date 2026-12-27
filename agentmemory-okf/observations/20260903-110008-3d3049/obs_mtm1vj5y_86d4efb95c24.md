---
type: CommandRun
title: Tesseract OCR on menu-bar crop produced gibberish
description: OCR attempt on the top right portion of menubar_full.png
resource: agentmemory://observation/obs_mtm1vj5y_86d4efb95c24
tags: ["OCR", "Tesseract OCR", "Pillow image cropping", "image upscaling", "status bar text extraction", "commandrun"]
timestamp: 2026-09-03T21:41:44.513043+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 2
confidence: 1
---
# Summary

An OCR attempt was made to read menu-bar or status-bar text from menubar_full.png. The command cropped and enlarged the right-side top strip before running Tesseract, but the extracted text remained unreadable despite successful execution.

## Facts
- Command ran in /tmp and cropped the top 10 pixels of menubar_full.png to the right half, from x = int(width * 0.5) to width.
- The crop was resized 10x with LANCZOS and saved as menubar_right.png.
- Tesseract was run with --psm 7 and produced the text: hier DQSMUWHE BAS €BRAOtL_ Dnaoaeweieomnmo BAt*O B OC WhoI 4H
- The command exited with code 0 and reported no error, but the OCR output is garbled.

## Concepts
- OCR
- Tesseract OCR
- Pillow image cropping
- image upscaling
- status bar text extraction

## Files
- `/tmp/menubar_full.png`
- `/tmp/menubar_right.png`
- `/tmp/menubar_ocr3.txt`

_Importance: 2 · Confidence: 1_
