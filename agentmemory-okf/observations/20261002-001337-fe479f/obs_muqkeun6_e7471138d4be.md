---
type: FileRead
title: Read app.py image processing loop lines 320-370
description: Inspected imgtagplus/app.py to understand vector handling, XMP writing, and error flow
resource: agentmemory://observation/obs_muqkeun6_e7471138d4be
tags: ["vector rasterization", "XMP metadata writing", "CLI error handling", "image tagging pipeline", "fileread"]
timestamp: 2026-10-02T06:11:25.984074+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 3
confidence: 1
---
# Summary

The inspected section shows the core per-image processing loop in imgtagplus/app.py, covering vector rasterization, tagging, XMP output, and error recovery. It clarifies how unsupported vector files and unexpected exceptions are handled before continuing or aborting a batch.

## Facts
- Code is in /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py lines 320-370.
- For vector inputs, the loop calls rasterize_vector(img_path, target_px=getattr(args, "vector_px", DEFAULT_RASTER_PX)) and uses raster.path in _tag_with(tagger, raster.path, args).
- Catches VectorFormatError and UnsupportedVectorError, increments error_count, logs "Unsupported vector file", and calls _prompt_on_error with a custom message, args.input_timeout, args.silent, and args.continue_on_error.
- If _prompt_on_error returns false, it logs "Aborting at user request." and breaks; otherwise continues to the next image.
- Non-vector files call _tag_with(tagger, img_path, args) directly, then extract tag_names and log up to 10 tags plus a debug line with full results.
- Writes XMP via write_xmp(img_path, tag_names, output_dir=args.output_dir, overwrite=getattr(args, "overwrite", False)), adds the parent directory to xmp_dirs, calls _refresh_scan_feedback(img_path), and increments success_count.
- A broad except Exception increments error_count, logs "ERROR processing" with exc_info=True, and invokes _prompt_on_error using the same timeout/silent/continue_on_error options.

## Concepts
- vector rasterization
- XMP metadata writing
- CLI error handling
- image tagging pipeline

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 3 · Confidence: 1_
