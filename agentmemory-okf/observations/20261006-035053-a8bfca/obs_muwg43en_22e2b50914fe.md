---
type: file_edit
title: Sidecar naming convention changed to full filename + .xmp
description: tests/test_metadata.py updated to expect panel.png.xmp instead of panel.xmp
resource: agentmemory://observation/obs_muwg43en_22e2b50914fe
tags: ["XMP sidecar naming", "metadata path resolution", "extension collision avoidance", "file_edit"]
timestamp: 2026-10-06T08:57:42.715636+00:00
source: agentmemory
session_id: 20261006_035053_a8bfca
importance: 7
confidence: 1
---
# Summary

Tests in tests/test_metadata.py were updated to reflect a new sidecar naming scheme where the XMP sidecar keeps the full image filename and appends .xmp (e.g. sample.jpg.xmp rather than sample.xmp). A new resolve_xmp_path helper is now imported, and a collision-avoidance test confirms panel.png and panel.dxf no longer share a sidecar. This implies corresponding implementation changes are needed in imgtagplus/metadata.py.

## Facts
- sidecar_path_for_image now returns image.parent / "sample.jpg.xmp" instead of image.with_suffix(".xmp")
- test_write_xmp_creates_sidecar_with_escaped_tags now asserts xmp_path.name == "sample.jpg.xmp"
- New import added: resolve_xmp_path from imgtagplus.metadata
- New test test_sidecar_path_keeps_full_name_so_extensions_do_not_collide ensures panel.png and panel.dxf get distinct sidecars
- Change prevents extension collisions (e.g. png vs dxf with same stem sharing one sidecar)

## Concepts
- XMP sidecar naming
- metadata path resolution
- extension collision avoidance

## Files
- `tests/test_metadata.py`
- `imgtagplus/metadata.py`

_Importance: 7 · Confidence: 1_
