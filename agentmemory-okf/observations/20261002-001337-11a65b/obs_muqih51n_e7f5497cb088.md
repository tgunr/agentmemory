---
type: FileRead
title: Read XMP metadata functions from metadata.py
description: lines 43-135 of imgtagplus/metadata.py
resource: agentmemory://observation/obs_muqih51n_e7f5497cb088
tags: ["XMP sidecar metadata", "dc:subject tag storage", "XML escaping", "fileread"]
timestamp: 2026-10-02T05:17:13.544733+00:00
source: agentmemory
session_id: 20261002_001337_11a65b
importance: 5
confidence: 1
---
# Summary

Read the XMP metadata writing module showing how tags are persisted to sidecar files. The write_xmp function merges existing tags by default, builds an XML document with proper escaping, and writes UTF-8 encoded XMP. Related helpers compute sidecar paths and read tags back, treating missing files as empty.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py
- Function write_xmp writes or merges XMP sidecar files (.xmp) for images
- Tags are stored in dc:subject as rdf:Bag with XML escaping for & < >
- Existing tags are merged with new tags unless overwrite=True replaces them entirely
- Helper functions include sidecar_path_for_image, read_xmp_tags, and _build_xmp
- XMP output uses xpacket, xmpmeta, rdf:RDF with dc, xmp, and lr namespaces
- Missing sidecars return empty list rather than raising errors

## Concepts
- XMP sidecar metadata
- dc:subject tag storage
- XML escaping

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 5 · Confidence: 1_
