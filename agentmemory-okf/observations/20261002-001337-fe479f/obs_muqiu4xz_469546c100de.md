---
type: CommandRun
title: Read image tagging batch loop from imgtagplus/app.py
description: sed lines 260-330 in /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
resource: agentmemory://observation/obs_muqiu4xz_469546c100de
tags: ["batch image tagging", "XMP sidecar metadata", "vector rasterization", "error handling with user prompts", "commandrun"]
timestamp: 2026-10-02T05:27:19.939775+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

The terminal command extracted lines 260-330 of imgtagplus/app.py, revealing the core batch image-tagging loop. It handles both raster and vector images (rasterizing vectors to temp PNG), supports progress callbacks, writes XMP sidecars, and includes granular error handling with user prompts to continue or abort on failures.

## Facts
- Command: sed -n '260,330p' imgtagplus/app.py; workdir: /Users/davec/Desktop/DXF/imgtagplus-fork
- Loop iterates images with enumerate starting at 1, logging "[%d/%d] Tagging: %s"
- Optional progress_callback(idx, len(images), str(img_path)) is invoked with exception handling
- Vector files (suffix in VECTOR_EXTENSIONS) are rasterized via rasterize_vector() into temp PNG, tagged, then sidecar written against original vector
- --no-vector flag (args.no_vector) skips vector files
- Vector rasterization target_px comes from args.vector_px or DEFAULT_RASTER_PX
- Vector errors VectorFormatError and UnsupportedVectorError are caught separately and prompt user via _prompt_on_error
- Non-vector files are tagged directly with _tag_with(tagger, img_path, args)
- Tag results logged (first 10 names), XMP sidecar written via write_xmp() with overwrite from args.overwrite
- xmp_dirs set tracks parent directories; _refresh_scan_feedback called; success_count incremented
- General exceptions increment error_count, log with exc_info, and prompt user to continue or abort
- Abort occurs if _prompt_on_error returns False, logging "Aborting at user request."

## Concepts
- batch image tagging
- XMP sidecar metadata
- vector rasterization
- error handling with user prompts

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
