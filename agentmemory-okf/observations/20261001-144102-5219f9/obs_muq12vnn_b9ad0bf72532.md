---
type: FileRead
title: Read XMP sidecar metadata module
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py
resource: agentmemory://observation/obs_muq12vnn_b9ad0bf72532
tags: ["XMP sidecar files", "dc:subject metadata", "XML namespace registration", "ElementTree", "metadata merging", "fileread"]
timestamp: 2026-10-01T21:10:14.714784+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 3
confidence: 1
---
# Summary

Read the metadata.py module which implements XMP sidecar writing for ImgTagPlus. It handles creating and merging Adobe-compatible XMP metadata with keywords stored in dc:subject, supports multiple DAM applications, and gracefully handles missing sidecars by returning empty tag lists rather than raising errors.

## Facts
- Module writes Adobe-compatible XMP sidecar files (.xmp) storing keywords in dc:subject
- Recognized by Lightroom, Bridge, Darktable, digiKam, XnView, and most DAM systems
- Registered XML namespaces: x, rdf, dc, xmp, xmpMM, lr via ElementTree
- write_xmp(image_path, tags, output_dir=None, overwrite=False) merges existing tags unless overwrite=True
- Output path defaults to image_path.stem + ".xmp" in the image's parent directory
- read_xmp_tags returns sorted tags, treating missing sidecars as empty metadata (no error)
- Internal helpers: _build_xmp constructs XML string; _read_existing_tags parses existing sidecar

## Concepts
- XMP sidecar files
- dc:subject metadata
- XML namespace registration
- ElementTree
- metadata merging

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 3 · Confidence: 1_
