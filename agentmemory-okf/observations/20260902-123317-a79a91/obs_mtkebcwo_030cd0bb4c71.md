---
type: CommandRun
title: Cluster sign detections and re-OCR sharpest crops
description: OCR pipeline for Arabic/Persian sign text across video frames
resource: agentmemory://observation/obs_mtkebcwo_030cd0bb4c71
tags: ["OCR clustering", "Arabic OCR", "التعرف الضوئي على الحروف", "Image upscaling", "Frame deduplication", "commandrun"]
timestamp: 2026-09-02T17:54:25.940618+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 5
confidence: 1
---
# Summary

Python code clustered nearby OCR sign detections from ocr_all.txt, chose the sharpest frame from each cluster, cropped and upscaled regions 6x with LANCZOS, then re-ran OCR using Vision Arabic and tesseract Persian/Arabic to compare recognition quality on enhanced crops. Ten clusters were produced and saved as crops2/c00_f100.png through c09_f226.png.

## Facts
- 10 clusters detected from ocr_all.txt across frames 100-226
- Sharpest frame per cluster selected via PIL FIND_EDGES standard deviation
- Crops upscaled 6x with LANCZOS and saved to crops2/ directory
- Re-OCR run with Vision(ar-SA), tesseract(fas), and tesseract(ara)
- Cluster threshold: Δframe ≤ 6, Δx < 0.15, Δy < 0.15
- Source file ocr_all.txt, working directory /tmp/tt
- Pillow getdata deprecation warning (removed in Pillow 14)
- Command completed in 31.24s with exit code 0

## Concepts
- OCR clustering
- Arabic OCR
- التعرف الضوئي على الحروف
- Image upscaling
- Frame deduplication

## Files
- `ocr_all.txt`
- `crops2/c00_f100.png`
- `crops2/c01_f104.png`
- `crops2/c02_f105.png`
- `crops2/c03_f109.png`
- `crops2/c04_f108.png`
- `crops2/c05_f115.png`
- `crops2/c06_f152.png`
- `crops2/c07_f160.png`
- `crops2/c08_f174.png`
- `crops2/c09_f226.png`
- `/tmp/tt/ocr`

_Importance: 5 · Confidence: 1_
