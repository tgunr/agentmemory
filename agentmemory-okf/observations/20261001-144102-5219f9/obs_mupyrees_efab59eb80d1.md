---
type: FileRead
title: XMP sidecar metadata module read
description: imgtagplus/metadata.py - Adobe XMP sidecar writer for keyword metadata
resource: agentmemory://observation/obs_mupyrees_efab59eb80d1
tags: ["XMP sidecar", "dc:subject keywords", "ElementTree XML namespaces", "metadata merging", "fileread"]
timestamp: 2026-10-01T20:05:19.922566+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 3
confidence: 1
---
# Summary

Read the metadata.py module from the imgtagplus-fork project. It implements XMP sidecar file writing that stores image keywords in dc:subject, with support for merging existing tags and reading back tags from .xmp sidecars.

## Facts
- Path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py
- Module writes Adobe-compatible XMP sidecar files (.xmp) storing keywords in dc:subject
- Recognized by Lightroom, Bridge, Darktable, digiKam, XnView, and other DAM systems
- Defines XMP namespaces: x, rdf, dc, xmp, xmpMM, lr registered with ElementTree
- write_xmp(image_path, tags, output_dir=None, overwrite=False) merges existing tags unless overwrite=True
- sidecar_path_for_image returns {stem}.xmp path beside the source image by default
- read_xmp_tags returns sorted tags or empty list when sidecar is missing
- Internal helpers _build_xmp and _read_existing_tags construct and parse XMP XML

## Concepts
- XMP sidecar
- dc:subject keywords
- ElementTree XML namespaces
- metadata merging

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 3 · Confidence: 1_
