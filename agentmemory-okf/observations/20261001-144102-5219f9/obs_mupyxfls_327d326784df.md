---
type: FileRead
title: Read imgtagplus/metadata.py XMP sidecar module
description: Project: /Users/davec/Desktop/DXF/imgtagplus-fork
resource: agentmemory://observation/obs_mupyxfls_327d326784df
tags: ["XMP sidecar metadata", "dc:subject keywords", "xml.etree.ElementTree", "image DAM metadata", "fileread"]
timestamp: 2026-10-01T20:10:01.404581+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 4
confidence: 1
---
# Summary

Read the imgtagplus/metadata.py module which handles XMP sidecar file creation and tag management for the ImgTagPlus image tagging application. The module builds Adobe-compatible XMP XML with registered namespaces and supports merge/overwrite semantics. The companion tags.py was requested but its content was truncated from the output.

## Facts
- Command read imgtagplus/metadata.py and imgtagplus/tags.py; output truncated after metadata.py
- metadata.py implements XMP sidecar file writer storing keywords in dc:subject field
- Uses xml.etree.ElementTree with namespaces: x, rdf, dc, xmp, xmpMM, lr
- Public functions: write_xmp, sidecar_path_for_image, read_xmp_tags
- write_xmp merges existing tags by default; overwrite=True replaces entirely
- XMP output written as UTF-8 text to {image_path.stem}.xmp alongside image
- Missing sidecars treated as empty metadata (returns []) rather than error
- tags.py content was not captured due to output truncation

## Concepts
- XMP sidecar metadata
- dc:subject keywords
- xml.etree.ElementTree
- image DAM metadata

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 4 · Confidence: 1_
