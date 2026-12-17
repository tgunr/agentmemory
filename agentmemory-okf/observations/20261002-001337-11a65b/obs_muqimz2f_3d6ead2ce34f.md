---
type: FileRead
title: Read app.py image processing loop
description: Inspecting the main image tagging and vector rasterization logic
resource: agentmemory://observation/obs_muqimz2f_3d6ead2ce34f
tags: ["vector rasterization", "XMP sidecar files", "image tagging pipeline", "error handling loop", "fileread"]
timestamp: 2026-10-02T05:21:45.734163+00:00
source: agentmemory
session_id: 20261002_001337_11a65b
importance: 5
confidence: 1
---
# Summary

The user read a segment of the main application loop in app.py. This section reveals how the application differentiates between standard images and vector drawings, specifically how it handles the intermediate rasterization step required for tagging vector files.

## Facts
- The loop iterates through images and handles both raster and vector formats.
- Vector files are processed by rasterizing them into temporary PNGs using `rasterize_vector` before tagging.
- Metadata is written via `write_xmp` which creates sidecar files.
- Supports a `--no-vector` flag to skip vector files.
- Errors in vector processing (VectorFormatError, UnsupportedVectorError) trigger a user prompt via `_prompt_on_error`.

## Concepts
- vector rasterization
- XMP sidecar files
- image tagging pipeline
- error handling loop

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
