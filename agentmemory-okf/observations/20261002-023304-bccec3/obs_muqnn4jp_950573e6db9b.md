---
type: FileRead
title: Read metadata.py
description: Examining XMP and JSON sidecar management logic
resource: agentmemory://observation/obs_muqnn4jp_950573e6db9b
tags: ["XMP sidecar", "dc:subject", "metadata management", "XML namespaces", "JSON sidecar", "fileread"]
timestamp: 2026-10-02T07:41:50.913665+00:00
source: agentmemory
session_id: 20261002_023304_bccec3
importance: 5
confidence: 1
---
# Summary

The user read the metadata.py file to understand how the application manages image metadata. The file reveals a dual-sidecar strategy: XMP for interoperability with DAM systems and a custom JSON file for application-specific state.

## Facts
- The module handles Adobe-compatible XMP sidecar files (.xmp).
- Tags are stored in the <dc:subject> field.
- It also manages a separate <.imgtagplus.json> sidecar for internal bookkeeping (derived tags, user edits, feedback).
- The JSON sidecar is kept separate from XMP to hide internal data from DAM software.
- Uses xml.etree.ElementTree with registered namespaces (x, rdf, dc, xmp, xmpMM, lr).

## Concepts
- XMP sidecar
- dc:subject
- metadata management
- XML namespaces
- JSON sidecar

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 5 · Confidence: 1_
