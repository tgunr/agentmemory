---
type: file_edit
title: Add sibling PNG currency check before skipping vector files
description: Modified vector-file skip logic in imgtagplus/app.py
resource: agentmemory://observation/obs_muwe5mlm_c2332d852603
tags: ["image tagging", "vector file handling", "sibling PNG cache check", "file_edit"]
timestamp: 2026-10-06T08:02:55.015700+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 5
confidence: 1
---
# Summary

Patched imgtagplus/app.py to refine when vector files (DXF/SVG/PDF) are skipped with "Use PNG" disabled. Previously any vector file was skipped when PNG conversion was disallowed. Now a vector file is skipped only if no current sibling PNG exists; if a current sibling PNG is present, tagging proceeds. This allows tagging vector files whose PNG output is already up to date.

## Facts
- Path: /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/app.py
- Old condition: skip if is_vector_path(img_path) and not use_png
- New condition: additionally require not sibling_png_is_current(img_path)
- Lint status: ok
- Patch applied successfully

## Concepts
- image tagging
- vector file handling
- sibling PNG cache check

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
