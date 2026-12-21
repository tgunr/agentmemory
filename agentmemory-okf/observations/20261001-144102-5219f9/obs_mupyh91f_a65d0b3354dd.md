---
type: FileRead
title: Read XMP sidecar writer module
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py
resource: agentmemory://observation/obs_mupyh91f_a65d0b3354dd
tags: ["XMP sidecar metadata", "dc:subject keywords", "XML namespace registration", "ファイルメタデータ側車ファイル", "fileread"]
timestamp: 2026-10-01T19:57:26.399859+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 5
confidence: 1
---
# Summary

Read the metadata.py module which implements XMP sidecar file generation for ImgTagPlus. The module provides write_xmp(), read_xmp_tags(), and sidecar_path_for_image() with support for merging or overwriting existing XMP tags using Adobe-compatible XML namespaces.

## Facts
- Module writes Adobe-compatible XMP sidecar files (.xmp) storing keywords in dc:subject
- write_xmp() merges existing tags by default or replaces them when overwrite=True
- XML namespaces registered: x, rdf, dc, xmp, xmpMM, lr
- read_xmp_tags() returns sorted tags or empty list if sidecar missing
- sidecar_path_for_image() computes .xmp path next to source image by default
- Internal helper _build_xmp() constructs the full XMP XML document string

## Concepts
- XMP sidecar metadata
- dc:subject keywords
- XML namespace registration
- ファイルメタデータ側車ファイル

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 5 · Confidence: 1_
