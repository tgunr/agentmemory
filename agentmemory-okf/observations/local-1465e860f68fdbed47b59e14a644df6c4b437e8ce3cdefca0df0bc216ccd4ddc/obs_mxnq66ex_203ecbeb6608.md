---
type: CommandRun
title: Search for tag-related logic in metadata.py
description: Grep results for 'tag' in imgtagplus/metadata.py
resource: agentmemory://observation/obs_mxnq66ex_203ecbeb6608
tags: ["XMP sidecar", "JSON sidecar", "dc:subject", "tagging taxonomy", "metadata management", "commandrun"]
timestamp: 2026-12-14T20:28:27.513213+00:00
source: agentmemory
session_id: local-1465e860f68fdbed47b59e14a644df6c4b437e8ce3cdefca0df0bc216ccd4ddc
importance: 5
confidence: 1
---
# Summary

The user searched for "tag" within metadata.py to understand how the system handles image tagging. The results reveal a dual-sidecar system using both XMP and a custom JSON format for managing taxonomy and user edits.

## Facts
- The module handles XMP sidecar files (name.ext.xmp) and ImgTagPlus JSON sidecars (.imgtagplus.json).
- Functions include _read_existing_tags, _build_xmp, read_xmp_tags, remove_xmp_tags, and tag_sidecar_path_for_image.
- Supports merging tags or overwriting them entirely via an overwrite flag.
- Uses dc:subject for XMP tag storage.
- The JSON sidecar stores 'derived_tags' and 'user_tags'.

## Concepts
- XMP sidecar
- JSON sidecar
- dc:subject
- tagging taxonomy
- metadata management

## Files
- `imgtagplus/metadata.py`

_Importance: 5 · Confidence: 1_
