---
type: FileRead
title: Read app_view.py image tagging loop (lines 286-369)
description: /tmp/app_view.py — model loading and per-image processing
resource: agentmemory://observation/obs_muqmdg0p_675fb055fbac
tags: ["FlorenceTagger AI model loading", "image tagging pipeline", "XMP sidecar writing", "vector rasterization", "error handling with user prompts", "fileread"]
timestamp: 2026-10-02T07:06:19.606754+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 5
confidence: 1
---
# Summary

Read lines 286-369 of /tmp/app_view.py, revealing the core image processing pipeline: AI model loading with FlorenceTagger, a per-image loop that handles vector rasterization, tagging, XMP sidecar writing, progress callbacks, and structured error handling with user prompts for continuation decisions.

## Facts
- Lines 286-292 resolve a model to a Hugging Face ID and instantiate FlorenceTagger with model_id, model_dir, and accelerator.
- Lines 294-297 catch model-load exceptions, log with exc_info, stop the monitor, and return 1.
- Lines 300-302 initialize xmp_dirs set, success_count, and error_count before the image loop.
- Lines 304-369 iterate over images, invoking an optional progress_callback for each item.
- Vector files matching VECTOR_EXTENSIONS are rasterized via rasterize_vector into a temp PNG, tagged, then sidecar is written against the original vector file.
- The --no-vector flag skips vector files; VectorFormatError and UnsupportedVectorError trigger _prompt_on_error for user-controlled continue/abort.
- Non-vector images are tagged directly with _tag_with; results are logged and written as XMP sidecars via write_xmp with overwrite support.
- A general exception handler around tagging increments error_count, logs with exc_info, and prompts the user on whether to continue.

## Concepts
- FlorenceTagger AI model loading
- image tagging pipeline
- XMP sidecar writing
- vector rasterization
- error handling with user prompts

## Files
- `/tmp/app_view.py`

_Importance: 5 · Confidence: 1_
