---
type: file_edit
title: Skip vector images when Use PNG disabled
description: Modified imgtagplus/app.py to skip DXF/SVG/PDF tagging unless PNG conversion is enabled and pass use_png to taggers.
resource: agentmemory://observation/obs_muwdqpjj_50c94e50ff4e
tags: ["imgtagplus", "vector files DXF SVG PDF", "Use PNG disabled", "tag_image", "CLIP tagger", "Florence-2 VLM", "use_png parameter", "file_edit"]
timestamp: 2026-10-06T07:51:18.988828+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 5
confidence: 1
---
# Summary

The patch prevents vector image files from being processed when PNG conversion is disabled, avoiding errors, and ensures taggers receive the use_png setting. This changes behavior in imgtagplus image tagging for mixed image/vector inputs.

## Facts
- Added a check in image processing: if is_vector_path(img_path) and not use_png, logs "Skipped (vector file, Use PNG disabled): %s" and continues.
- Vector files are DXF/SVG/PDF per comment; they are only tagged when PNG conversion is allowed.
- Added use_png=use_png to both the CLIP tagger call with tags/threshold and the Florence-2 fallback call with max_tags only.
- Cleaned up trailing whitespace in the Florence-2 comment.
- Patch applied successfully to /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/app.py; lint status ok.

## Concepts
- imgtagplus
- vector files DXF SVG PDF
- Use PNG disabled
- tag_image
- CLIP tagger
- Florence-2 VLM
- use_png parameter

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
