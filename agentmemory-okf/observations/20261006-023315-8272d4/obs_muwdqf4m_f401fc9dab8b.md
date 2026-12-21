---
type: file_edit
title: Add use_png flag and generalize vector render import in tagger.py
description: _load_image now supports SVG/PDF via vector_render and can skip PNG creation
resource: agentmemory://observation/obs_muwdqf4m_f401fc9dab8b
tags: ["CLIP image tagging", "vector file rasterization", "DXF/SVG/PDF rendering", "画像タグ付け", "ベクター画像変換", "file_edit"]
timestamp: 2026-10-06T07:51:05.492345+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 6
confidence: 1
---
# Summary

The _load_image static method in the CLIP tagger was refactored to use the generalized vector_render module instead of the DXF-only dxf_render module, extending tagging support to SVG and PDF files. A new use_png parameter (default True) is forwarded as create= to resolve_image_for_tagging, allowing callers to avoid generating sibling PNGs.

## Facts
- Signature changed from _load_image(path: Path) to _load_image(path: Path, use_png: bool = True) in imgtagplus/tagger.py
- Import changed from imgtagplus.dxf_render.resolve_image_for_tagging to imgtagplus.vector_render.resolve_image_for_tagging
- Call is now Image.open(resolve_image_for_tagging(path, create=use_png)).convert("RGB")
- Docstring updated: DXF/SVG/PDF vector files are converted to sibling PNG first, created only when use_png is enabled
- Previous docstring noted DXF renders were cached under ~/.cache/imgtagplus/dxf_renders/
- Lint status ok; file modified at /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/tagger.py
- surrounding logic (resize with centre crop) unchanged

## Concepts
- CLIP image tagging
- vector file rasterization
- DXF/SVG/PDF rendering
- 画像タグ付け
- ベクター画像変換

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/tagger.py`

_Importance: 6 · Confidence: 1_
