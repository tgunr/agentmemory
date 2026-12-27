---
type: FileRead
title: Read XMP sidecar writer metadata.py
description: imgtagplus fork metadata module
resource: agentmemory://observation/obs_mupxwsbh_044b2b687c5c
tags: ["XMP sidecar files", "dc:subject metadata", "XML namespaces", "image metadata writing", "fileread"]
timestamp: 2026-10-01T19:41:31.608376+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 3
confidence: 1
---
# Summary

Read the metadata.py module which implements XMP sidecar file generation for the ImgTagPlus image tagging tool. The module provides functions to write, read, and locate XMP sidecars, with tag merging support and graceful handling of missing sidecar files. This is the core metadata persistence layer for keyword tagging.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py
- Module writes Adobe-compatible XMP sidecar files (.xmp) storing keywords in dc:subject
- Public functions: write_xmp, sidecar_path_for_image, read_xmp_tags
- write_xmp merges existing tags with new tags unless overwrite=True, writes sorted merged tags
- read_xmp_tags returns empty list for missing sidecars instead of raising errors
- XML namespaces registered: x, rdf, dc, xmp, xmpMM, lr
- Sidecar filename derived from image stem with .xmp extension

## Concepts
- XMP sidecar files
- dc:subject metadata
- XML namespaces
- image metadata writing

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 3 · Confidence: 1_
