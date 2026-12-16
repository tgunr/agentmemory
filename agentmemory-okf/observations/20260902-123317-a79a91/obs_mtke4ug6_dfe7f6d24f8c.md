---
type: CommandRun
title: Run Tesseract OCR on frame samples
description: Comparing Faselli (fas) and Arabic (ara) OCR results
resource: agentmemory://observation/obs_mtke4ug6_dfe7f6d24f8c
tags: ["OCR", "Tesseract", "Faselli", "Arabic language processing", "image frame analysis", "commandrun"]
timestamp: 2026-09-02T17:49:22.081421+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 5
confidence: 1
---
# Summary

The agent executed a shell script to perform OCR on specific image frames using Tesseract. It compared single-language recognition (Faselli and Arabic) against a combined language model to evaluate recognition quality for the target text.

## Facts
- Processed frame numbers: 0100, 0104, 0105, 0107, 0108, 0109, 0115, 0119, 0152, 0160, 0164, 0174, 0226, 0227
- OCR engines used: Tesseract with language settings 'fas', 'ara', and 'fas+ara'
- TESSDATA_PREFIX set to /tmp/tt
- Results summarized in /tmp/tt/tess_results/summary.txt

## Concepts
- OCR
- Tesseract
- Faselli
- Arabic language processing
- image frame analysis

## Files
- `/tmp/tt/tess_results/summary.txt`

_Importance: 5 · Confidence: 1_
