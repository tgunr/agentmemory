---
type: file_edit
title: Generalize _load_image for vector formats with use_png flag
description: Switch from dxf_render to vector_render resolver in VLM image loading
resource: agentmemory://observation/obs_muwdqff5_5b7b4ba7c5b0
tags: ["VLM image loading", "vector format rasterization", "DXF/SVG/PDF rendering", "PNG conversion caching", "Pillow Image conversion", "file_edit"]
timestamp: 2026-10-06T07:51:05.870664+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 5
confidence: 1
---
# Summary

The VLM image loader was refactored to delegate vector-format handling to a new vector_render module supporting DXF, SVG, and PDF, with an optional use_png flag controlling whether a sibling PNG is generated. This generalizes the previous DXF-only rasterization path and allows callers to skip PNG creation.

## Facts
- Modified VLM._load_image in imgtagplus/vlm.py to add a `use_png: bool = True` parameter
- Import changed from `imgtagplus.dxf_render.resolve_image_for_tagging` to `imgtagplus.vector_render.resolve_image_for_tagging`
- Call now passes `create=use_png` to resolve_image_for_tagging
- Docstring updated: DXF/SVG/PDF files convert to a sibling PNG, created only when use_png is enabled
- Lint status ok

## Concepts
- VLM image loading
- vector format rasterization
- DXF/SVG/PDF rendering
- PNG conversion caching
- Pillow Image conversion

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/vlm.py`
- `imgtagplus/vector_render.py`

_Importance: 5 · Confidence: 1_
