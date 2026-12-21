---
type: FileRead
title: Read XMP sidecar writer metadata.py
description: ImgTagPlus metadata.py XMP generation and tag reading
resource: agentmemory://observation/obs_mupu64qm_75f020db524c
tags: ["XMP sidecar", "dc:subject", "ElementTree XML namespaces", "metadata merging", "Adobe-compatible XMP", "fileread"]
timestamp: 2026-10-01T17:56:49.147226+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 2
confidence: 1
---
# Summary

The tool read metadata.py from the ImgTagPlus fork, which implements XMP sidecar creation and tag retrieval. It generates Adobe-compatible XMP with keywords in dc:subject and supports merging or replacing tags. Missing sidecars are treated as empty metadata.

## Facts
- File is /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py and defines XMP sidecar writing for ImgTagPlus.
- write_xmp(image_path, tags, output_dir=None, overwrite=False) writes or merges an .xmp sidecar and returns its Path; defaults output to image parent and names sidecar by image stem plus .xmp.
- Without overwrite, existing tags are read and merged as a sorted union; overwrite replaces existing tags entirely. Output directory is created if needed and file is written UTF-8.
- read_xmp_tags(image_path, output_dir=None) returns sorted tags from the sidecar and returns an empty list when the sidecar is missing.
- XMP stores keywords in dc:subject and uses namespaces x, rdf, dc, xmp, xmpMM, and lr registered with ElementTree to preserve prefixes.
- The module is documented as Adobe-compatible XMP recognized by Lightroom, Bridge, Darktable, digiKam, XnView, and other DAM systems.

## Concepts
- XMP sidecar
- dc:subject
- ElementTree XML namespaces
- metadata merging
- Adobe-compatible XMP

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 2 · Confidence: 1_
