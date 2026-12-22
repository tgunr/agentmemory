---
type: FileRead
title: Viewed Image Analysis & OCR skill reference
description: skill_view loaded references/image-analysis-and-ocr.md for productivity-tools
resource: agentmemory://observation/obs_mtkhjz16_78752eac33b7
tags: ["OCR", "Tesseract", "image metadata inspection", "image preprocessing", "physical measurement from pixels", "image analysis", "fileread"]
timestamp: 2026-09-02T19:25:06.711048+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 4
confidence: 1
---
# Summary

The skill_view tool loaded the Image Analysis & OCR reference markdown for the productivity-tools skill. It documents procedures for inspecting image metadata, running Tesseract OCR with preprocessing, handling OCR failures, and measuring physical object size from images using a reference scale. The observation matters because it establishes the project's documented approach to visual data extraction and measurement constraints.

## Facts
- Skill name: productivity-tools
- File path: references/image-analysis-and-ocr.md
- Skill covers image metadata inspection using sips, ImageMagick identify, and Python PIL
- OCR performed with Tesseract including page segmentation modes and ImageMagick preprocessing (grayscale, auto-level, resize)
- Physical object measurement formula: object_physical_size = (object_pixels / reference_pixels) × reference_physical_size
- Guidance states physical measurements cannot be claimed from image metadata alone; a reference object of known size is required
- Recommendation to stop OCR after 3-5 failed attempts and report confirmed metadata versus unknowns
- Cross-reference to ocr-and-documents skill for PDFs and scanned documents
- Source path: /Users/davec/.hermes/skills/productivity/productivity-tools/references/image-analysis-and-ocr.md

## Concepts
- OCR
- Tesseract
- image metadata inspection
- image preprocessing
- physical measurement from pixels
- image analysis

## Files
- `references/image-analysis-and-ocr.md`

_Importance: 4 · Confidence: 1_
