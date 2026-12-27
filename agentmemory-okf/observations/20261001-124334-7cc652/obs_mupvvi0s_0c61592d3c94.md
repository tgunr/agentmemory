---
type: FileRead
title: Read metadata.py XMP sidecar writer (partial)
description: ImgTagPlus XMP metadata module, lines 1-100 of 148
resource: agentmemory://observation/obs_mupvvi0s_0c61592d3c94
tags: ["XMP sidecar", "Adobe XMP metadata", "dc:subject keywords", "fileread"]
timestamp: 2026-10-01T18:44:32.375373+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 4
confidence: 1
---
# Summary

Read the first 100 lines of the ImgTagPlus metadata module, which implements XMP sidecar generation and merging for image keywords. The file defines three public functions and internal helpers; output was truncated at line 100, leaving _build_xmp and _read_existing_tags partially unread.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py (148 lines total, read first 100)
- Module generates Adobe-compatible XMP sidecar .xmp files storing keywords in dc:subject field
- Public API: write_xmp(image_path, tags, output_dir=None, overwrite=False), sidecar_path_for_image(image_path, output_dir=None), read_xmp_tags(image_path, output_dir=None)
- write_xmp merges existing tags unless overwrite=True; writes UTF-8 text via _build_xmp
- Registers XML namespaces: x, rdf, dc, xmp, xmpMM, lr
- Missing sidecars treated as empty in read_xmp_tags

## Concepts
- XMP sidecar
- Adobe XMP metadata
- dc:subject keywords

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 4 · Confidence: 1_
