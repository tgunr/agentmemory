---
type: file_edit
title: Tagger._load_image now routes DXF paths through resolve_image_for_tagging
description: Path: /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/tagger.py
resource: agentmemory://observation/obs_muvcf9h7_9c0c792da7e1
tags: ["DXF rendering", "image loading pipeline", "CLIP tagger", "DXF レンダリング", "file_edit"]
timestamp: 2026-10-05T14:26:39.153880+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 5
confidence: 1
---
# Summary

A patch edited tagger.py so that Tagger._load_image no longer opens the path directly; instead it delegates to resolve_image_for_tagging, which handles DXF vector drawings by rasterizing them to cached PNGs before CLIP processing. This extends the tagger to support DXF inputs in addition to regular image files.

## Facts
- Changed _load_image static method in Tagger class to call resolve_image_for_tagging(path) from imgtagplus.dxf_render before opening the image.
- DXF vector drawings are rasterized to PNG and cached under ~/.cache/imgtagplus/dxf_renders/.
- Old code: img = Image.open(path).convert("RGB"); new code: img = Image.open(resolve_image_for_tagging(path)).convert("RGB").
- Docstring updated to mention DXF rasterization and cache location.
- Patch applied successfully; diff mostly shows line-ending normalization (\r\n) plus the functional change in _load_image.

## Concepts
- DXF rendering
- image loading pipeline
- CLIP tagger
- DXF レンダリング

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/tagger.py`

_Importance: 5 · Confidence: 1_
