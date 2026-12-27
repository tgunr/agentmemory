---
type: FileRead
title: Read metadata.py XMP and taxonomy sidecar helpers
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py (lines 90-176)
resource: agentmemory://observation/obs_muq38tik_543f62da7c9c
tags: ["XMP sidecar", "metadata read-modify-write", "dc:subject tags", "fileread"]
timestamp: 2026-10-01T22:10:51.112918+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 3
confidence: 1
---
# Summary

Read the middle section of metadata.py covering XMP sidecar path resolution, tag reading/writing, and the start of the taxonomy JSON sidecar definitions. This reveals the read-modify-write sidecar model and the owned key set for .imgtagplus.json files.

## Facts
- sidecar_path_for_image resolves sidecar location, defaulting to image_path.parent when output_dir is None
- read_xmp_tags returns sorted tags from XMP sidecar, treating missing sidecars as empty list
- _build_xmp constructs full XMP XML with dc:subject rdf:Bag of escaped rdf:li entries
- _read_existing_tags parses dc:subject tags via ElementTree, returning a set; logs warning on ParseError
- TAG_SIDECAR_SUFFIX is ".imgtagplus.json"; owned keys include schema_version, file_hash, filename, derived_tags, user_tags

## Concepts
- XMP sidecar
- metadata read-modify-write
- dc:subject tags

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 3 · Confidence: 1_
