---
type: FileRead
title: Read metadata.py XMP sidecar writer module
description: ImgTagPlus metadata.py - Adobe-compatible XMP sidecar generation
resource: agentmemory://observation/obs_mupvbl8i_feb4424bd98b
tags: ["XMP sidecar", "dc:subject keywords", "XML namespace registration", "metadata merge", "fileread"]
timestamp: 2026-10-01T18:29:03.423739+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

Read the metadata module that handles XMP sidecar file generation for ImgTagPlus. It provides write_xmp, sidecar_path_for_image, and read_xmp_tags, merging existing tags by default and supporting overwrite mode. Content was truncated during read but the public API and namespace setup are visible.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py
- Module writes/merges Adobe-compatible XMP sidecar (.xmp) files storing keywords in dc:subject
- Registered namespaces: x, rdf, dc, xmp, xmpMM, lr
- write_xmp(image_path, tags, output_dir=None, overwrite=False) returns Path; merges existing tags unless overwrite=True
- sidecar_path_for_image(image_path, output_dir=None) returns sidecar_dir / "{stem}.xmp"
- read_xmp_tags(image_path, output_dir=None) returns sorted list, empty list if sidecar missing
- Internal helpers _build_xmp and _read_existing_tags construct/parse XMP XML
- Output uses utf-8 encoding; output_dir created with parents=True if missing

## Concepts
- XMP sidecar
- dc:subject keywords
- XML namespace registration
- metadata merge

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 5 · Confidence: 1_
