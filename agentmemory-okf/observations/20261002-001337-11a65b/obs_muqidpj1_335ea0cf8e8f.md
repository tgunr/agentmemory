---
type: FileRead
title: Read imgtagplus/metadata.py XMP sidecar writer
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py
resource: agentmemory://observation/obs_muqidpj1_335ea0cf8e8f
tags: ["XMP sidecar", "dc:subject metadata", "DAM systems", "JSON sidecar", "ElementTree XML namespaces", "tag merging", "fileread"]
timestamp: 2026-10-02T05:14:33.467066+00:00
source: agentmemory
session_id: 20261002_001337_11a65b
importance: 3
confidence: 1
---
# Summary

Read the metadata.py module which handles XMP sidecar generation and JSON taxonomy sidecar management for ImgTagPlus. The module bridges AI-derived tags and human edits into Adobe-compatible XMP format while keeping internal bookkeeping in a separate JSON sidecar invisible to DAM software.

## Facts
- File implements XMP sidecar file writer (.xmp) for ImgTagPlus, storing keywords in dc:subject field
- Recognized by Lightroom, Bridge, Darktable, digiKam, XnView and other DAM systems
- Also owns taxonomy JSON sidecar (.imgtagplus.json) carrying derived_tags, user tags, deletions, overrides, feedback_for_future_scans
- JSON sidecar is separate from XMP so DAM software never sees internal bookkeeping
- XML namespaces registered: x, rdf, dc, xmp, xmpMM, lr via ET.register_namespace
- write_xmp() writes or merges tags into existing sidecar unless overwrite=True
- read_xmp_tags() returns sorted tags; missing sidecars treated as empty rather than error
- sidecar_path_for_image() returns {stem}.xmp path in output_dir or image parent directory

## Concepts
- XMP sidecar
- dc:subject metadata
- DAM systems
- JSON sidecar
- ElementTree XML namespaces
- tag merging

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 3 · Confidence: 1_
