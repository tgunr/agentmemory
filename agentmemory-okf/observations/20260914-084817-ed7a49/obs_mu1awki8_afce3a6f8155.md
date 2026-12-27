---
type: Error
title: Tesseract OCR command failed due to missing stdin image
description: Python frame preprocessing script aborted on first OCR call
resource: agentmemory://observation/obs_mu1awki8_afce3a6f8155
tags: ["OCR with Tesseract", "PIL image preprocessing", "subprocess stdin handling", "error"]
timestamp: 2026-09-14T13:51:02.090607+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 4
confidence: 1
---
# Summary

The preprocessing portion of the script ran before OCR, but the Tesseract call passed input=None while requesting stdin input, causing a CalledProcessError. As a result, no OCR output was produced and processing stopped after the first preprocessed frame.

## Facts
- Script read filenames from /tmp/barn_concat_list.txt and opened /tmp/barn_frames/{base}.jpg
- Each frame was cropped to region (1580, 930, 1920, 1050), converted to grayscale, contrast enhanced 4.0, sharpened, and saved under /tmp/barn_pre/{base}.png
- Tesseract was invoked as subprocess with arguments ['tesseract','stdin','stdout','--psm','7',...] and input=None
- Tesseract exited with non-zero status 1 because no image bytes were supplied on stdin
- Failure occurred at line 22 during the first file's OCR step

## Concepts
- OCR with Tesseract
- PIL image preprocessing
- subprocess stdin handling

## Files
- `/tmp/barn_concat_list.txt`

_Importance: 4 · Confidence: 1_
