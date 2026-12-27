---
type: FileRead
title: Read imgtagplus/metadata.py — XMP sidecar writer
description: Post-tool observation from read_file hook
resource: agentmemory://observation/obs_muptpwoy_b8aa7194b117
tags: ["XMP sidecar writer", "dc:subject keywords", "Adobe XMP metadata", "fileread"]
timestamp: 2026-10-01T17:44:12.220248+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 3
confidence: 1
---
# Summary

Read the metadata.py module that implements XMP sidecar file writing for ImgTagPlus. It provides functions to write, merge, and read XMP metadata sidecars, using dc:subject for keywords and registering standard Adobe XMP namespaces. Missing sidecars are handled gracefully as empty metadata.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py
- Module writes Adobe-compatible XMP sidecar files (.xmp) storing keywords in dc:subject
- Public API: write_xmp(image_path, tags, output_dir=None, overwrite=False) -> Path; sidecar_path_for_image(image_path, output_dir=None); read_xmp_tags(image_path, output_dir=None)
- write_xmp merges new tags with existing sidecar tags unless overwrite=True; output defaults to image parent directory
- read_xmp_tags returns sorted tags or empty list if sidecar missing (no exception raised)
- Registered XML namespaces: x, rdf, dc, xmp, xmpMM, lr; _build_xmp constructs the XMP XML document
- Recognized by Lightroom, Bridge, Darktable, digiKam, XnView and other DAM systems

## Concepts
- XMP sidecar writer
- dc:subject keywords
- Adobe XMP metadata

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 3 · Confidence: 1_
