---
type: FileRead
title: Read XMP sidecar metadata module
description: imgtagplus/metadata.py - Adobe XMP sidecar writer for ImgTagPlus
resource: agentmemory://observation/obs_mupyttbw_eced87acddfa
tags: ["XMP sidecar", "dc:subject keywords", "XML namespaces", "image metadata", "fileread"]
timestamp: 2026-10-01T20:07:12.565696+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 4
confidence: 1
---
# Summary

Read the metadata.py module which implements XMP sidecar file generation for ImgTagPlus. It exposes write_xmp for creating/merging XMP metadata, read_xmp_tags for reading existing tags, and sidecar_path_for_image for path resolution. The module registers standard XMP namespaces and handles merge-vs-overwrite semantics for keyword tags stored in dc:subject.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py
- Module writes Adobe-compatible XMP sidecar files (.xmp) storing keywords in dc:subject
- Public API: write_xmp(image_path, tags, output_dir=None, overwrite=False), sidecar_path_for_image(), read_xmp_tags()
- XML namespaces registered: x, rdf, dc, xmp, xmpMM, lr
- Existing tags are merged with new tags unless overwrite=True; output is sorted
- Missing sidecars treated as empty metadata rather than raising errors
- Sidecar file naming: {image_stem}.xmp in image's directory by default

## Concepts
- XMP sidecar
- dc:subject keywords
- XML namespaces
- image metadata

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 4 · Confidence: 1_
