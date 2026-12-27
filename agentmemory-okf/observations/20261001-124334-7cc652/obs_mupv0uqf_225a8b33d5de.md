---
type: FileRead
title: Read XMP sidecar writer module metadata.py
description: imgtagplus-fork / imgtagplus / metadata.py
resource: agentmemory://observation/obs_mupv0uqf_225a8b33d5de
tags: ["XMP sidecar metadata", "dc:subject keywords", "XML namespace registration", "DAM compatibility", "fileread"]
timestamp: 2026-10-01T18:20:42.515260+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

Read the metadata.py module which handles XMP sidecar file generation for ImgTagPlus. It provides functions to write, merge, and read XMP metadata with Adobe-compatible namespace handling, enabling keyword persistence across major digital asset management applications.

## Facts
- File implements an XMP sidecar writer (.xmp) that stores keywords in dc:subject, compatible with Lightroom, Bridge, Darktable, digiKam, XnView, and other DAM systems.
- XML namespaces registered via ET.register_namespace: x, rdf, dc, xmp, xmpMM, lr.
- write_xmp() writes or merges tags into a sidecar; supports overwrite flag to replace existing tags entirely.
- read_xmp_tags() returns sorted tags from a sidecar; missing sidecars return an empty list instead of raising.
- Sidecar path defaults to image directory with same stem plus .xmp extension.

## Concepts
- XMP sidecar metadata
- dc:subject keywords
- XML namespace registration
- DAM compatibility

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 5 · Confidence: 1_
