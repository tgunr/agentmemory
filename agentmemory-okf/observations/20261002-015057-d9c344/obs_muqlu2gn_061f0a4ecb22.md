---
type: FileRead
title: Read metadata.py XMP sidecar writer
description: imgtagplus/metadata.py — XMP and JSON sidecar management
resource: agentmemory://observation/obs_muqlu2gn_061f0a4ecb22
tags: ["XMP sidecar files", "dc:subject metadata", "JSON sidecar separation", "DAM system compatibility", "fileread"]
timestamp: 2026-10-02T06:51:15.571364+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 5
confidence: 1
---
# Summary

Read the metadata.py module which implements XMP sidecar file writing for ImgTagPlus. The module handles both XMP (.xmp) files for DAM compatibility and a separate JSON sidecar (.imgtagplus.json) for internal bookkeeping like derived tags and user overrides. Key functions include write_xmp (with merge/overwrite semantics), sidecar_path_for_image, and read_xmp_tags (graceful on missing files).

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py
- Writes Adobe-compatible XMP sidecar files (.xmp) storing keywords in dc:subject
- Also owns taxonomy JSON sidecar (.imgtagplus.json) with derived_tags, user tags, deletions, overrides, feedback_for_future_scans
- XML namespaces registered: x, rdf, dc, xmp, xmpMM, lr
- write_xmp() merges existing tags by default, supports overwrite mode, writes sorted tags to .xmp sidecar
- sidecar_path_for_image() returns .xmp path based on image stem
- read_xmp_tags() treats missing sidecars as empty metadata (no error)
- JSON sidecar deliberately separate from XMP so DAM software never sees internal bookkeeping

## Concepts
- XMP sidecar files
- dc:subject metadata
- JSON sidecar separation
- DAM system compatibility

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 5 · Confidence: 1_
