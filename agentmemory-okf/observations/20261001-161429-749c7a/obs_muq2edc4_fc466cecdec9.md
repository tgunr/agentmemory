---
type: FileRead
title: Read metadata.py XMP sidecar writer module
description: imgtagplus/metadata.py, first 305 lines (truncated at line ~101)
resource: agentmemory://observation/obs_muq2edc4_fc466cecdec9
tags: ["XMP sidecar", "XML namespaces", "dc:subject metadata", "DAM systems", "sidecar files", "fileread"]
timestamp: 2026-10-01T21:47:10.464500+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 5
confidence: 1
---
# Summary

Read the first portion of metadata.py, which implements XMP sidecar file writing and reading for ImgTagPlus. The module handles both XMP (.xmp) sidecars for DAM compatibility and a separate JSON sidecar (.imgtagplus.json) for internal bookkeeping. Key functions include write_xmp with merge/overwrite behavior, read_xmp_tags with graceful missing-file handling, and namespace registration for Adobe XMP.

## Facts
- Module writes Adobe-compatible XMP sidecar files (.xmp) storing keywords in dc:subject, recognized by Lightroom, Bridge, Darktable, digiKam, XnView, and other DAM systems
- Module also owns JSON sidecar (.imgtagplus.json) carrying analyzer derived_tags plus human edits: user tags, deletions, overrides, and feedback_for_future_scans artifact
- JSON sidecar is deliberately separate from XMP so DAM software never sees internal bookkeeping
- write_xmp() merges new tags with existing XMP tags unless overwrite=True, returns Path to written .xmp file
- XML namespaces registered: x, rdf, dc, xmp, xmpMM, lr via ET.register_namespace
- read_xmp_tags() returns sorted tags from XMP sidecar; missing sidecars treated as empty rather than error
- sidecar_path_for_image() returns {stem}.xmp path in image directory or specified output_dir

## Concepts
- XMP sidecar
- XML namespaces
- dc:subject metadata
- DAM systems
- sidecar files

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 5 · Confidence: 1_
