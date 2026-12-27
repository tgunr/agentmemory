---
type: FileRead
title: XMP sidecar writer module read
description: imgtagplus/metadata.py
resource: agentmemory://observation/obs_muq0i7sj_a187ba58a846
tags: ["XMP sidecar files", "dc:subject metadata", "XML namespace registration", "image metadata management", "fileread"]
timestamp: 2026-10-01T20:54:10.669371+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 3
confidence: 1
---
# Summary

The agent read metadata.py from the imgtagplus project, which implements XMP sidecar file writing for image keyword metadata. The module handles namespace registration, tag merging with existing sidecars, and reading tags back, enabling interoperability with major digital asset management applications.

## Facts
- Module writes Adobe-compatible XMP sidecar files (.xmp) storing keywords in dc:subject
- Recognized by Lightroom, Bridge, Darktable, digiKam, XnView, and other DAM systems
- XML namespaces x, rdf, dc, xmp, xmpMM, lr are registered via ET.register_namespace
- Public API: write_xmp(image_path, tags, output_dir=None, overwrite=False), sidecar_path_for_image(), read_xmp_tags()
- Internal helpers: _build_xmp(tags, source_filename), _read_existing_tags(xmp_path)
- Supports merging with existing sidecar tags or full overwrite; defaults to same directory as source image
- Missing sidecars return empty list rather than raising errors
- File content was truncated after approximately line 102 inside _build_xmp

## Concepts
- XMP sidecar files
- dc:subject metadata
- XML namespace registration
- image metadata management

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 3 · Confidence: 1_
