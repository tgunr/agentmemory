---
type: FileRead
title: Read core tagging pipeline in app.py
description: Lines 179-260 of imgtagplus/app.py showing model loading and image processing loop
resource: agentmemory://observation/obs_muq2p6mk_398b1f313dbb
tags: ["AI image tagging pipeline", "FlorenceTagger", "vector rasterization", "XMP sidecar writing", "fileread"]
timestamp: 2026-10-01T21:55:34.984568+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 5
confidence: 1
---
# Summary

Read a section of imgtagplus/app.py revealing the AI tagging pipeline: model initialization (Tagger or FlorenceTagger), per-image processing with progress reporting, vector rasterization fallback, tag logging, and XMP sidecar generation. This is the core business logic of the application.

## Facts
- Model loading supports either Tagger with precomputed TAGS embeddings or FlorenceTagger from imgtagplus.vlm using a resolved Hugging Face ID
- Image processing loop iterates over images with progress callback support and logs first 10 tags per image
- Vector files are detected via VECTOR_EXTENSIONS, optionally skipped with --no-vector, and rasterized via rasterize_vector with DEFAULT_RASTER_PX before tagging
- Vector errors (VectorFormatError, UnsupportedVectorError) trigger _prompt_on_error to decide whether to continue or abort
- Tag results are written as XMP sidecars via write_xmp with overwrite controlled by args.overwrite
- Model load failures are caught, logged with exc_info, monitor is stopped, and the function returns 1

## Concepts
- AI image tagging pipeline
- FlorenceTagger
- vector rasterization
- XMP sidecar writing

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
