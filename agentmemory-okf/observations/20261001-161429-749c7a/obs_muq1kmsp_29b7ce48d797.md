---
type: FileRead
title: Read metadata.py implementation
description: Examining XMP and JSON sidecar management logic
resource: agentmemory://observation/obs_muq1kmsp_29b7ce48d797
tags: ["XMP sidecar files", "Metadata taxonomy", "XML namespaces", "DAM (Digital Asset Management) compatibility", "JSON sidecar", "fileread"]
timestamp: 2026-10-01T21:24:03.044093+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 5
confidence: 1
---
# Summary

I read the metadata.py file to understand how the application manages image metadata sidecars. The implementation distinguishes between public XMP tags for DAM compatibility and private JSON files for internal application state.

## Facts
- The module handles Adobe-compatible XMP sidecar files (.xmp) for storing keywords in the dc:subject field.
- It also manages a separate taxonomy JSON sidecar (.imgtagplus.json) for internal bookkeeping (derived_tags, user edits, feedback).
- The JSON sidecar is kept separate from XMP to prevent DAM software from seeing internal metadata.
- Uses xml.etree.ElementTree with registered namespaces (adobe, rdf, dc, xmp, xmpMM, lr).
- Provides functions for writing/merging XMP (write_xmp), reading XMP (read_xmp_tags), and path resolution (sidecar_path_for_image).

## Concepts
- XMP sidecar files
- Metadata taxonomy
- XML namespaces
- DAM (Digital Asset Management) compatibility
- JSON sidecar

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 5 · Confidence: 1_
