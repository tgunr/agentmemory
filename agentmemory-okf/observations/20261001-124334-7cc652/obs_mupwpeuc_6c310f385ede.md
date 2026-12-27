---
type: file_edit
title: Add vector image rasterization to tagging pipeline in app.py
description: Post-tool-call patch output modifying image tagging logic
resource: agentmemory://observation/obs_mupwpeuc_6c310f385ede
tags: ["vector image rasterization", "image tagging pipeline", "file format handling", "file_edit"]
timestamp: 2026-10-01T19:07:47.936048+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

A patch edit replaced the tagger.tag_image() dispatch logic in app.py with a vector-aware workflow. Vector-format images are now optionally skipped (--no-vector), rasterized to temporary PNGs, tagged via a shared _tag_with helper, and sidecars are written against the original vector file. Errors during rasterization are caught and handled with user prompting, while non-vector images flow through the same _tag_with helper. Lint passed cleanly.

## Facts
- File modified: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
- Replaced direct tagger.tag_image() calls (CLIP/Florence-2 branching) with vector-aware logic
- New logic checks img_path.suffix.lower() against VECTOR_EXTENSIONS
- Vector files are rasterized via rasterize_vector() then tagged via _tag_with(tagger, raster.path, args)
- Non-vector files use _tag_with(tagger, img_path, args)
- Handles VectorFormatError and UnsupportedVectorError with error_count increment, logging, and _prompt_on_error user flow
- Supports --no-vector flag to skip vector files via getattr(args, "no_vector", False)
- Uses vector_px argument or DEFAULT_RASTER_PX for rasterization target resolution
- Patch applied successfully; lint status: ok

## Concepts
- vector image rasterization
- image tagging pipeline
- file format handling

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
