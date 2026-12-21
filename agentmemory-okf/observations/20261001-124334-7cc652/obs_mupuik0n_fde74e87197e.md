---
type: FileRead
title: Read metadata.py XMP sidecar writer module
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py
resource: agentmemory://observation/obs_mupuik0n_fde74e87197e
tags: ["XMP sidecar files", "dc:subject metadata", "XML namespace registration", "fileread"]
timestamp: 2026-10-01T18:06:28.819909+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 4
confidence: 1
---
# Summary

Read the metadata.py module from the imgtagplus-fork project. This module handles XMP sidecar file generation for image tagging, compatible with major DAM systems like Lightroom and Darktable. It provides write, read, and merge functionality for keyword metadata stored in dc:subject fields.

## Facts
- Module writes Adobe-compatible XMP sidecar files (.xmp) storing keywords in dc:subject
- Uses xml.etree.ElementTree with registered namespaces: x, rdf, dc, xmp, xmpMM, lr
- write_xmp() creates or merges XMP sidecars; supports overwrite flag and output_dir parameter
- read_xmp_tags() returns sorted tags from sidecar, treating missing files as empty
- sidecar_path_for_image() computes .xmp path from image stem
- Content truncated around line 103 inside _build_xmp() helper

## Concepts
- XMP sidecar files
- dc:subject metadata
- XML namespace registration

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 4 · Confidence: 1_
