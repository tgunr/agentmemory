---
type: file_edit
title: Add use_png parameter to tag_image
description: Patch updated imgtagplus/tagger.py to control PNG loading in image tagging
resource: agentmemory://observation/obs_muwdqbt3_14501baf670c
tags: ["Python method signature", "image tagging", "vector image PNG fallback", "Pyright diagnostics", "file_edit"]
timestamp: 2026-10-06T07:51:01.188788+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 5
confidence: 1
---
# Summary

The patch extends tag_image with a use_png flag and forwards it to _load_image so vector files can require a current sibling PNG. However, Pyright reports that _load_image does not accept use_png, so the change likely needs a matching update to _load_image or another fix. This matters because the intended PNG fallback behavior is currently incompatible with the existing loader signature.

## Facts
- Modified /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/tagger.py.
- Added use_png: bool = True to the tag_image method signature and updated its docstring.
- Docstring now states that when use_png is disabled, vector files without a current sibling PNG raise FileNotFoundError and callers should skip them.
- Changed the internal call to self._load_image(image_path, use_png=use_png).
- LSP diagnostics report ERROR [258:44] No parameter named "use_png" [reportCallIssue] from Pyright.
- The patch output also reports lint status ok, but the Pyright diagnostic remains an introduced issue.

## Concepts
- Python method signature
- image tagging
- vector image PNG fallback
- Pyright diagnostics

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/tagger.py`

_Importance: 5 · Confidence: 1_
