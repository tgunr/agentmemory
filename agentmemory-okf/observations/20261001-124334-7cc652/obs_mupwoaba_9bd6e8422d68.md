---
type: file_edit
title: Added converter imports and _tag_with dispatcher to app.py
description: imgtagplus-fork/imgtagplus/app.py patched via post_tool_call hook
resource: agentmemory://observation/obs_mupwoaba_9bd6e8422d68
tags: ["image tagging pipeline", "Florence-2 VLM", "CLIP tagger", "converter imports", "file_edit"]
timestamp: 2026-10-01T19:06:55.410715+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

A patch was applied to app.py introducing vector rasterization imports and a new _tag_with helper that selects tagger arguments depending on whether the tagger precomputes tag embeddings. This supports different backends: CLIP-style taggers receive tags and threshold, while Florence-2 VLMs only get max_tags.

## Facts
- Added imports from imgtagplus.converter: DEFAULT_RASTER_PX, VECTOR_EXTENSIONS, ConversionError, UnsupportedVectorError, VectorFormatError, rasterize_vector
- Added _tag_with function that dispatches CLIP taggers (tags/threshold/max_tags) vs Florence-2 VLMs (max_tags only) based on precompute_tag_embeddings attribute
- Patch succeeded; import block reorganized in /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py

## Concepts
- image tagging pipeline
- Florence-2 VLM
- CLIP tagger
- converter imports

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
