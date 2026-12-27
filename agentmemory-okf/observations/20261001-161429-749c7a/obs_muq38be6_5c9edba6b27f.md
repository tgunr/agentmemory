---
type: FileRead
title: Inspect imgtagplus tagging loop in app.py
description: Lines ~204-300 of main processing loop
resource: agentmemory://observation/obs_muq38be6_5c9edba6b27f
tags: ["vector rasterization", "XMP sidecar", "tagging pipeline", "fileread"]
timestamp: 2026-10-01T22:10:27.626112+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 3
confidence: 1
---
# Summary

The tagging loop processes each image, handling vector formats by rasterizing to a temporary PNG before tagging while still writing the sidecar against the original file. Errors are reported with _prompt_on_error and counted; successful runs record the XMP output directory.

## Facts
- File: imgtagplus/app.py, lines ~204-300
- Loop iterates images with progress_callback(idx, len(images), path)
- Vector files (VECTOR_EXTENSIONS) are rasterized via rasterize_vector() into a temp PNG, tagged, then XMP sidecar written against original vector path
- --no-vector skips vector files
- Non-vector images tagged directly with _tag_with(tagger, img_path, args)
- XMP sidecar written via write_xmp(img_path, tag_names, output_dir=args.output_dir, overwrite=...)
- Tracks success_count, error_count, xmp_dirs; errors handled by _prompt_on_error
- Monitor stopped and stats collected at end of loop

## Concepts
- vector rasterization
- XMP sidecar
- tagging pipeline

## Files
- `imgtagplus/app.py`

_Importance: 3 · Confidence: 1_
