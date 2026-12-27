---
type: FileRead
title: Read metadata.py XMP tag functions
description: imgtagplus project, lines 188-227 of 449
resource: agentmemory://observation/obs_mwza4gvi_17eeec35e2d6
tags: ["XMP metadata", "XMP sidecar", "image tagging", "dc:subject bag", "メタデータ管理", "fileread"]
timestamp: 2026-11-27T17:52:45.678786+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 3
confidence: 1
---
# Summary

Read lines 188-227 of metadata.py showing read_xmp_tags and remove_xmp_tags functions that manage XMP sidecar metadata for images. The functions handle missing sidecars gracefully and use case-insensitive keyword matching for removal operations.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/metadata.py
- File size: 17757 bytes, total lines: 449, read was truncated
- read_xmp_tags returns sorted tags from XMP sidecar, falls back to legacy <stem>.xmp, treats missing sidecars as empty
- remove_xmp_tags removes keywords from XMP sidecar dc:subject bag with case- and whitespace-insensitive matching
- remove_xmp_tags returns None when no sidecar, no match, or nothing removed
- Read succeeded with no error

## Concepts
- XMP metadata
- XMP sidecar
- image tagging
- dc:subject bag
- メタデータ管理

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/metadata.py`

_Importance: 3 · Confidence: 1_
