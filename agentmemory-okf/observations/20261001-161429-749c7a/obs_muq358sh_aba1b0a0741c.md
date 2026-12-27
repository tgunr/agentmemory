---
type: FileRead
title: Main tagging loop in app.py (lines 204-287)
description: Core run() processing loop: vector rasterization, tagging, XMP sidecars, error handling
resource: agentmemory://observation/obs_muq358sh_aba1b0a0741c
tags: ["vector rasterization", "XMP sidecar", "error handling", "progress callback", "fileread"]
timestamp: 2026-10-01T22:08:04.282529+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 6
confidence: 1
---
# Summary

The main run loop processes each image: vector drawings are rasterized into a temp PNG and tagged on that, then the XMP sidecar is written against the original vector file; raster images are tagged directly. Errors and unsupported vectors invoke _prompt_on_error for continue/abort decisions. The file read was truncated mid-summary.

## Facts
- Read /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py offset 204 limit 110
- Loop iterates images with idx/len; calls optional progress_callback(idx, len, str(img_path))
- Vector files (VECTOR_EXTENSIONS) validated/rasterized via rasterize_vector(img_path, target_px=vector_px or DEFAULT_RASTER_PX) context manager; tagged on raster.path; XMP written against original vector file
- --no-vector flag skips vector files with log "skipped (--no-vector)"
- VectorFormatError/UnsupportedVectorError caught, error_count incremented, _prompt_on_error decides continue/abort
- Raster images tagged via _tag_with(tagger, img_path, args)
- tag_names extracted as [t for t, _ in results]; write_xmp(img_path, tag_names, output_dir=args.output_dir, overwrite=args.overwrite) writes sidecar; parent added to xmp_dirs
- Generic exceptions increment error_count, log with exc_info=True, then _prompt_on_error
- After loop: monitor.stop(), total_runtime formatted, summary lines begin

## Concepts
- vector rasterization
- XMP sidecar
- error handling
- progress callback

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 6 · Confidence: 1_
