---
type: CommandRun
title: Tesseract OCR failed to read cropped barn image
description: OCR attempt on a cropped frame from Ring_Barn_20260912_1221.jpg
resource: agentmemory://observation/obs_mu1ayk1i_a98ecc844e92
tags: ["OCR", "Tesseract", "Leptonica", "PIL image crop", "commandrun"]
timestamp: 2026-09-14T13:52:34.799165+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 4
confidence: 1
---
# Summary

A Python script cropped a region from a Ring barn frame and saved it as a PNG, then invoked Tesseract for OCR. Tesseract failed before producing text because Leptonica could not read the saved image, leaving the OCR result unavailable.

## Facts
- Cropped image region (1580, 930, 1920, 1050) was saved to /tmp/barn_single.png
- Tesseract was run with --psm 6 and output base /tmp/barn_single_out
- Tesseract exited with return code 1
- Leptonica reported the image file could not be read or found
- No OCR text output file was produced

## Concepts
- OCR
- Tesseract
- Leptonica
- PIL image crop

## Files
- `/tmp/barn_frames/Ring_Barn_20260912_1221.jpg`
- `/tmp/barn_single.png`

_Importance: 4 · Confidence: 1_
