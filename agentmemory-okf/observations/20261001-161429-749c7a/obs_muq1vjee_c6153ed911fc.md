---
type: FileRead
title: Read app.py model loading and per-image tagging loop
description: Lines 185-285 of imgtagplus/app.py, covering FlorenceTagger setup and vector/sidecar handling
resource: agentmemory://observation/obs_muq1vjee_c6153ed911fc
tags: ["XMP sidecar tagging", "FlorenceTagger Florence-2 vision model", "vector rasterization", "Python CLI argument handling", "error handling and continue-on-error logic", "fileread"]
timestamp: 2026-10-01T21:32:31.858193+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 2
confidence: 1
---
# Summary

The read captured the core image-processing flow in the imgtagplus CLI: model resolution through FlorenceTagger, then per-image tagging with XMP sidecar output. Vector formats are rasterized to temporary PNGs so tagging works while the sidecar is written against the original file, with configurable skip and error-continue behavior. This is central to understanding how the tool handles mixed image and vector inputs and failure modes.

## Facts
- Read lines 185-285 of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py (offset 185, limit 100); output was truncated after line ~268
- Model resolution maps a model_id to a Hugging Face ID, then instantiates FlorenceTagger with model_id, model_dir=args.model_dir, and accelerator from args
- Model load failure logs the error with exc_info, stops the monitor, and returns exit code 1
- Main loop iterates over images with index and total, calls progress_callback(idx, total, str(img_path)) and logs callback failures as warnings without aborting
- Files with suffixes in VECTOR_EXTENSIONS are validated and rasterized into an isolated temporary PNG by rasterize_vector with target_px=args.vector_px or DEFAULT_RASTER_PX, then tagged and written with a sidecar against the original vector file
- --no-vector skips vector files with an info log and continues; --overwrite controls sidecar overwrite in write_xmp
- VectorFormatError and UnsupportedVectorError increment error_count and route through _prompt_on_error with message, args.input_timeout, args.silent, args.continue_on_error; aborting breaks the loop
- Any other per-image exception increments error_count, logs ERROR with exc_info, and routes through _prompt_on_error
- write_xmp returns the sidecar path whose parent is added to an xmp_dirs set; success_count increments on success

## Concepts
- XMP sidecar tagging
- FlorenceTagger Florence-2 vision model
- vector rasterization
- Python CLI argument handling
- error handling and continue-on-error logic

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 2 · Confidence: 1_
