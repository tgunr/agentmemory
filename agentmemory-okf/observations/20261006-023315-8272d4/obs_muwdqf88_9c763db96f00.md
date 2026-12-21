---
type: file_edit
title: Add use_png parameter to VLM tag_image method
description: Propagate PNG-only loading toggle through tag_image in imgtagplus/vlm.py
resource: agentmemory://observation/obs_muwdqf88_9c763db96f00
tags: ["VLM image tagging", "PNG fallback for vector files", "Python type annotation forward reference / quoted generics", "Pyright LSP diagnostics", "file_edit"]
timestamp: 2026-10-06T07:51:05.622218+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 5
confidence: 1
---
# Summary

The patch adds a use_png flag to the VLM tag_image method so callers can disable fallback raster generation and skip vector files lacking a fresh sibling PNG. The change is incomplete: _load_image still lacks a use_png parameter, and the list[tuple[str, float]] return annotation triggers a Pyright runtime-subscript warning that requires quoting the annotation.

## Facts
- tag_image signature changed from (image_path: Path, max_tags: int = 15) to (image_path: Path, max_tags: int = 15, use_png: bool = True)
- Internal call updated to self._load_image(image_path, use_png=use_png)
- Docstring notes: when use_png is False, vector files without a current sibling PNG raise FileNotFoundError and callers should skip them
- Lint status ok; LSP (Pyright) reports errors
- Pyright error at line 256: subscripting list/tuple in return annotation causes runtime exception unless quoted (reportIndexIssue)
- Pyright error at line 262: No parameter named "use_png" — _load_image has not yet been updated to accept it (reportCallIssue)
- File path: /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/vlm.py

## Concepts
- VLM image tagging
- PNG fallback for vector files
- Python type annotation forward reference / quoted generics
- Pyright LSP diagnostics

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/vlm.py`

_Importance: 5 · Confidence: 1_
