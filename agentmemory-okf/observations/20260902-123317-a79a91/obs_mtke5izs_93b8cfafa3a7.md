---
type: CommandRun
title: Crop and upscale Arabic text regions
description: Processing OCR results for high-resolution image snippets
resource: agentmemory://observation/obs_mtke5izs_93b8cfafa3a7
tags: ["OCR post-processing", "image upscaling", "Arabic text detection (نص عربي)", "coordinate transformation", "Lanczos resampling", "commandrun"]
timestamp: 2026-09-02T17:49:53.890481+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 5
confidence: 1
---
# Summary

The script parses OCR data to identify Arabic text, crops those regions from source images with a significant margin, and upscales them for better visibility. This is likely part of a data preparation pipeline for improving Arabic OCR or vision model performance.

## Facts
- Input file 'ocr_all.txt' contains normalized vision coordinates and text.
- Detected 18 Arabic text regions; 17 unique crops generated.
- Crops are upscaled 4x using Lanczos resampling.
- Coordinate transformation: converts bottom-left origin normalized coordinates to top-left pixel coordinates.
- Expansion margin of 3x applied to crops for context.

## Concepts
- OCR post-processing
- image upscaling
- Arabic text detection (نص عربي)
- coordinate transformation
- Lanczos resampling

## Files
- `/tmp/tt/ocr_all.txt`
- `/tmp/tt/crops/`

_Importance: 5 · Confidence: 1_
