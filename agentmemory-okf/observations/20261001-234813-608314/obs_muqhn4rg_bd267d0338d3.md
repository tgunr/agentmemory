---
type: FileRead
title: Read metadata.py - XMP sidecar writer
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py
resource: agentmemory://observation/obs_muqhn4rg_bd267d0338d3
tags: ["XMP sidecar metadata", "dc:subject keywords", "DAM system integration", "fileread"]
timestamp: 2026-10-02T04:53:53.496717+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 5
confidence: 1
---
# Summary

Read the metadata.py module which handles XMP sidecar generation and JSON taxonomy sidecar management for the ImgTagPlus project. The module writes Adobe-compatible XMP files recognized by major DAM systems and keeps internal bookkeeping separate in a JSON sidecar so DAM software never sees it.

## Facts
- File implements XMP sidecar file writer (.xmp) for ImgTagPlus, storing keywords in dc:subject field
- Also owns taxonomy JSON sidecar (.imgtagplus.json) carrying derived_tags, user tags, deletions, overrides, and feedback_for_future_scans
- XML namespaces registered: x, rdf, dc, xmp, xmpMM, lr
- write_xmp() merges existing tags by default; overwrite=True replaces entirely
- read_xmp_tags() returns sorted tags; missing sidecars treated as empty, not an error
- Sidecar path derived from image stem with .xmp extension

## Concepts
- XMP sidecar metadata
- dc:subject keywords
- DAM system integration

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 5 · Confidence: 1_
