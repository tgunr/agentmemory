---
type: FileRead
title: Read metadata.py XMP sidecar writer
description: imgtagplus metadata module for Adobe XMP sidecar files
resource: agentmemory://observation/obs_muuy7zim_998fc381a870
tags: ["XMP sidecar files", "dc:subject metadata", "XML namespace registration", "Adobe XMP", "fileread"]
timestamp: 2026-10-05T07:49:05.035856+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 4
confidence: 1
---
# Summary

Read the metadata.py module which implements XMP sidecar file writing for ImgTagPlus. The module provides functions to write, merge, and read XMP metadata sidecars alongside image files, using standard Adobe XMP namespaces and the dc:subject field for keywords.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/metadata.py
- Module writes Adobe-compatible XMP sidecar files (.xmp) storing keywords in dc:subject
- Recognized by Lightroom, Bridge, Darktable, digiKam, XnView, and other DAM systems
- XML namespaces registered: x, rdf, dc, xmp, xmpMM, lr
- write_xmp() merges existing tags with new ones unless overwrite=True
- sidecar_path_for_image() derives .xmp path from image stem
- read_xmp_tags() returns sorted tags or empty list if sidecar missing

## Concepts
- XMP sidecar files
- dc:subject metadata
- XML namespace registration
- Adobe XMP

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/metadata.py`

_Importance: 4 · Confidence: 1_
