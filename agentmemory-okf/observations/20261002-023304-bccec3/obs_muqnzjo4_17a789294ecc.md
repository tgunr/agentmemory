---
type: FileRead
title: Read main image processing loop from app.py
description: imgtagplus/app.py lines 300-382
resource: agentmemory://observation/obs_muqnzjo4_17a789294ecc
tags: ["Image processing loop", "XMP sidecar writing", "Vector rasterization before tagging", "Error handling with user prompt", "Progress callback", "fileread"]
timestamp: 2026-10-02T07:51:30.385752+00:00
source: agentmemory
session_id: 20261002_023304_bccec3
importance: 4
confidence: 1
---
# Summary

Read the core image-processing loop in app.py, which iterates over images, dispatches vector files through rasterization before tagging, writes XMP sidecars, handles vector and general errors with user-continue-or-abort prompts, and collects runtime stats. This is the main business logic for batch tagging images and writing sidecar metadata.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
- Read offset 300 with limit 120, showing the per-image processing loop
- Loop tracks xmp_dirs set, success_count, and error_count counters
- Vector files (VECTOR_EXTENSIONS) are rasterized via rasterize_vector before tagging, then XMP sidecar is written against the original vector file
- --no-vector flag skips vector files; UnsupportedVectorError/VectorFormatError trigger _prompt_on_error for continue/abort
- Non-vector images are tagged directly via _tag_with(tagger, img_path, args)
- XMP sidecars written via write_xmp with output_dir and overwrite options
- Progress callback invoked per image with try/except; failures logged as warnings
- General exceptions during processing are caught, logged with exc_info, and also route through _prompt_on_error
- Loop ends by stopping monitor, computing runtime, and printing summary stats

## Concepts
- Image processing loop
- XMP sidecar writing
- Vector rasterization before tagging
- Error handling with user prompt
- Progress callback

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 4 · Confidence: 1_
