---
type: CommandRun
title: Tesseract OCR command failed decoding stderr
description: Image crop succeeded; subprocess capture_output text=True raised UnicodeDecodeError
resource: agentmemory://observation/obs_mu1aydj4_0779e7ccc28e
tags: ["OCR", "Tesseract", "subprocess encoding", "PIL image crop", "commandrun"]
timestamp: 2026-09-14T13:52:26.355078+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 4
confidence: 1
---
# Summary

The cropping step completed successfully, but the tesseract subprocess failed during output decoding because stderr contained non-UTF-8 bytes. The exception prevented reporting the return code or OCR result, so the command needs rerun with binary capture or errors='replace'.

## Facts
- Cropped /tmp/barn_frames/Ring_Barn_20260912_1221.jpg region (1580, 930, 1920, 1050) to /tmp/barn_single.png
- Saved crop size was 25513 bytes
- Invoked tesseract /tmp/barn_single.png /tmp/barn_single_out --psm 6 with capture_output=True and text=True
- Python raised UnicodeDecodeError decoding stderr at byte 0x89, position 246; return code and OCR text were not reported

## Concepts
- OCR
- Tesseract
- subprocess encoding
- PIL image crop

## Files
- `/tmp/barn_frames/Ring_Barn_20260912_1221.jpg`
- `/tmp/barn_single.png`

_Importance: 4 · Confidence: 1_
