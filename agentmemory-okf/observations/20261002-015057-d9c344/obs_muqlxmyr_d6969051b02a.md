---
type: FileRead
title: Read metadata.py XMP sidecar writer
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py
resource: agentmemory://observation/obs_muqlxmyr_d6969051b02a
tags: ["XMP sidecar metadata", "dc:subject keyword field", "imgtagplus", "XML namespace registration", "fileread"]
timestamp: 2026-10-02T06:54:02.105574+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 5
confidence: 1
---
# Summary

Read the first portion of metadata.py, which implements XMP sidecar generation for ImgTagPlus. The module writes Adobe-compatible XMP files recognized by Lightroom, Bridge, Darktable, and other DAM systems, while keeping internal bookkeeping in a separate JSON sidecar to avoid polluting DAM metadata.

## Facts
- File implements XMP sidecar file writer (.xmp) storing keywords in dc:subject field
- Also owns taxonomy JSON sidecar (.imgtagplus.json) for derived_tags, user edits, overrides, and feedback_for_future_scans
- write_xmp() merges tags with existing sidecar unless overwrite=True
- XML namespaces registered: x, rdf, dc, xmp, xmpMM, lr for ElementTree
- Functions include write_xmp(), sidecar_path_for_image(), read_xmp_tags()
- Missing XMP sidecars treated as empty metadata rather than error

## Concepts
- XMP sidecar metadata
- dc:subject keyword field
- imgtagplus
- XML namespace registration

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 5 · Confidence: 1_
