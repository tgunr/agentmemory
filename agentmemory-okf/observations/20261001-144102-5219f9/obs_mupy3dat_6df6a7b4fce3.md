---
type: FileRead
title: Read metadata.py
description: Examine XMP sidecar generation logic
resource: agentmemory://observation/obs_mupy3dat_6df6a7b4fce3
tags: ["XMP sidecar files", "dc:subject", "XML namespace", "metadata persistence", "fileread"]
timestamp: 2026-10-01T19:46:38.738669+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 5
confidence: 1
---
# Summary

The user read the implementation of metadata.py to understand how the application handles XMP sidecar creation and tag management. This file is central to how metadata is persisted and read for images.

## Facts
- The module generates Adobe-compatible XMP sidecar files (.xmp).
- Keywords are stored in the 'dc:subject' field.
- Uses xml.etree.ElementTree for XML construction.
- Supports merging tags with existing sidecars or full overwriting.
- Defined namespaces include adobe:ns:meta/, rdf, dc, xmp, xmpMM, and lr.

## Concepts
- XMP sidecar files
- dc:subject
- XML namespace
- metadata persistence

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 5 · Confidence: 1_
