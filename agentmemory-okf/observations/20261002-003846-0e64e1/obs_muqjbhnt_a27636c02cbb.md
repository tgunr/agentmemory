---
type: FileRead
title: Read image processing loop in imgtagplus app.py
description: Lines 240-283 of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
resource: agentmemory://observation/obs_muqjbhnt_a27636c02cbb
tags: ["FlorenceTagger AI model loading", "vector file rasterization pipeline", "XMP sidecar writing", "error handling with user prompts", "fileread"]
timestamp: 2026-10-02T05:40:49.573924+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 5
confidence: 1
---
# Summary

Read a section of imgtagplus/app.py showing the core image tagging pipeline: AI model initialization with FlorenceTagger, iteration over images with progress callbacks, special handling for vector files through rasterization, XMP sidecar generation, and structured error handling with continue/abort prompts. This is the main business logic of the application.

## Facts
- AI model loading uses FlorenceTagger from imgtagplus.vlm with resolved Hugging Face model ID from model_info["id"]
- Model loading failures log error, stop monitor, and return exit code 1
- Image processing iterates over images with progress_callback support and per-image try/except error handling
- Vector files (VECTOR_EXTENSIONS) are rasterized via rasterize_vector into temporary PNG before tagging, then sidecar written against original vector file
- --no-vector flag skips vector files; vector_px controls rasterization target pixels with DEFAULT_RASTER_PX fallback
- Vector errors (VectorFormatError, UnsupportedVectorError) trigger _prompt_on_error for continue/abort decision
- Tag results are written as XMP sidecars via write_xmp with overwrite control from args.overwrite
- Processing tracks success_count and error_count, logs tag names (first 10) and full debug results

## Concepts
- FlorenceTagger AI model loading
- vector file rasterization pipeline
- XMP sidecar writing
- error handling with user prompts

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
