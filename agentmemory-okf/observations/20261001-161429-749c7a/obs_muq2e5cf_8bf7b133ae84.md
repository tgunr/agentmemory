---
type: FileRead
title: Read app.py image processing loop and model loading
description: lines 185-268 of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
resource: agentmemory://observation/obs_muq2e5cf_8bf7b133ae84
tags: ["FlorenceTagger AI model loading", "image tagging loop", "XMP metadata sidecar writing", "vector rasterization", "progress callback", "error prompt handling", "fileread"]
timestamp: 2026-10-01T21:47:00.109362+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 3
confidence: 1
---
# Summary

Read the core processing section of app.py showing AI model initialization (FlorenceTagger), the per-image tagging loop with progress reporting, vector file rasterization fallback, XMP sidecar writing, and error-prompt logic for both vector and generic processing failures.

## Facts
- Lines 185-196 resolve model_id to a Hugging Face ID, instantiate FlorenceTagger, and log/return 1 on load failure
- Lines 198-268 iterate over images, invoke progress_callback(idx, len(images), str(img_path)), skip vectors when --no-vector is set, rasterize vectors via rasterize_vector into temporary PNG, tag with _tag_with(tagger, ...), write XMP sidecars via write_xmp, and track success_count/error_count
- Vector errors (VectorFormatError, UnsupportedVectorError) and generic exceptions trigger _prompt_on_error with message, timeout=args.input_timeout, silent=args.silent, continue_on_error=args.continue_error
- XMP parent directories are collected into xmp_dirs: set[Path]

## Concepts
- FlorenceTagger AI model loading
- image tagging loop
- XMP metadata sidecar writing
- vector rasterization
- progress callback
- error prompt handling

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 3 · Confidence: 1_
