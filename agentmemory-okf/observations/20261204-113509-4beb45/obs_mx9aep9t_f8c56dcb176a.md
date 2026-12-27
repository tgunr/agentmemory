---
type: file_write
title: Wrote aa_comparison.py image investigation script
description: Created scratch script to compare prototype vs comparison images using pixel metrics
resource: agentmemory://observation/obs_mx9aep9t_f8c56dcb176a
tags: ["image pixel comparison", "true positive false positive false negative metrics", "blue channel thresholding", "inlay investigation", "file_write"]
timestamp: 2026-12-04T17:58:24.881167+00:00
source: agentmemory
session_id: 20261204_113509_4beb45
importance: 4
confidence: 1
---
# Summary

A Python scratch script was written to investigate anti-aliasing in image inlays. It loads comparison PNGs and prototype solid PNGs, classifies pixels by color and blue-channel threshold, and reports TP/FP/FN with recall, precision, and IoU metrics. The file was created successfully and passed linting.

## Facts
- Wrote 841 bytes to /Users/davec/.hermes/cache/scratch/inlay_investigation/aa_comparison.py
- Script uses PIL and numpy to load RGB images and compute true positives, false positives, false negatives
- Compares source pixels (green [50,180,70] or red [230,70,55]) against prototype exterior ([31,32,44])
- Iterates blue channel thresholds (1, 16, 32, 64, 128, 200) and prints recall, precision, IoU
- Tool call succeeded with no errors; lint status ok

## Concepts
- image pixel comparison
- true positive false positive false negative metrics
- blue channel thresholding
- inlay investigation

## Files
- `/Users/davec/.hermes/cache/scratch/inlay_investigation/aa_comparison.py`

_Importance: 4 · Confidence: 1_
