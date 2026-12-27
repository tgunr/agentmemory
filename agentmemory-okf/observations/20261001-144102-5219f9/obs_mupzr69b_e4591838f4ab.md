---
type: FileRead
title: Read ImgTagPlus XMP sidecar metadata module
description: Read imgtagplus/metadata.py in the imgtagplus-fork repository
resource: agentmemory://observation/obs_mupzr69b_e4591838f4ab
tags: ["XMP sidecars", "dc:subject metadata", "Python XML ElementTree", "metadata merge logic", "DAM keyword storage", "fileread"]
timestamp: 2026-10-01T20:33:08.972768+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 3
confidence: 1
---
# Summary

A tool call displayed the beginning of ImgTagPlus metadata.py, revealing the XMP sidecar writer and its merge/read helpers. This matters because it defines how keywords are persisted and read from sidecar files.

## Facts
- The module is imgtagplus/metadata.py in /Users/davec/Desktop/DXF/imgtagplus-fork and implements XMP sidecar writing for ImgTagPlus.
- It writes Adobe-compatible .xmp files storing keywords in dc:subject, targeting Lightroom, Bridge, Darktable, digiKam, XnView, and other DAM systems.
- write_xmp(image_path, tags, output_dir=None, overwrite=False) defaults output_dir to the image parent, creates it, names the sidecar from image stem plus .xmp, merges existing tags as a sorted union unless overwrite is True, and returns the written sidecar path.
- Helper functions are sidecar_path_for_image and read_xmp_tags; read_xmp_tags returns sorted tags and treats a missing sidecar as an empty list rather than an error.
- XML namespaces registered include adobe:ns:meta/, RDF, dc, xap, xapMM, and Lightroom namespaces using ElementTree.
- The tool output was truncated after the start of read_xmp_tags, so the rest of that function body was not observed.

## Concepts
- XMP sidecars
- dc:subject metadata
- Python XML ElementTree
- metadata merge logic
- DAM keyword storage

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 3 · Confidence: 1_
