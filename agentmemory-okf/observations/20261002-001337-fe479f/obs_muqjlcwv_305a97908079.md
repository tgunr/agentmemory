---
type: CommandRun
title: Grep sidecar and XMP write functions in metadata.py
description: imgtagplus/metadata.py line references
resource: agentmemory://observation/obs_muqjlcwv_305a97908079
tags: ["XMP sidecar writing", "tag sidecar", "sidecar_path_for_image", "write_xmp", "write_tag_sidecar", "commandrun"]
timestamp: 2026-10-02T05:48:29.980783+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 4
confidence: 1
---
# Summary

Grep searched imgtagplus/metadata.py for sidecar path and XMP write functions, locating sidecar_path_for_image at line 89, TAG_SIDECAR_SUFFIX at line 199, write_xmp at line 43, and write_tag_sidecar at line 257. This establishes how the project constructs and writes image metadata sidecar files.

## Facts
- Line 89: def sidecar_path_for_image(image_path: Path, output_dir: Path | None = None) -> Path:
- Line 199: TAG_SIDECAR_SUFFIX = ".imgtagplus.json"
- Line 223: return base_dir / f"{image_path.name}{TAG_SIDECAR_SUFFIX}"
- Line 43: def write_xmp(image_path, tags, output_dir=None, overwrite=False) -> Path:
- Line 257: def write_tag_sidecar(image_path, *, derived_tags, user_tags, user_deletions, user_overrides, feedback, output_dir=None)
- File searched: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py

## Concepts
- XMP sidecar writing
- tag sidecar
- sidecar_path_for_image
- write_xmp
- write_tag_sidecar

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 4 · Confidence: 1_
