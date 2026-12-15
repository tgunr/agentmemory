---
type: CommandRun
title: Run OCR batch processing on frames
description: Executing ocr_batch tool and analyzing text detection coverage
resource: agentmemory://observation/obs_mtke0seu_e1cad7e7a966
tags: ["OCR batch processing", "text detection coverage", "image frame analysis", "commandrun"]
timestamp: 2026-09-02T17:46:12.817027+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 4
confidence: 1
---
# Summary

The agent ran a batch OCR process on a sequence of image frames located in /tmp/tt. The results show that approximately 64% of the frames contained detectable text, while 36% were empty.

## Facts
- Total frames analyzed: 252 (range 1-252)
- Frames with OCR detections: 162
- Frames with zero text detections: 90
- OCR output saved to ocr_all.txt
- Execution time: ~12.77 seconds

## Concepts
- OCR batch processing
- text detection coverage
- image frame analysis

## Files
- `/tmp/tt/ocr_all.txt`
- `/tmp/tt/frames/f_0[12][0-9][0-9].png`

_Importance: 4 · Confidence: 1_
