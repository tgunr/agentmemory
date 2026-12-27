---
type: CommandRun
title: STL file format inspection via Python regex
description: Checked cono.stl and standoff_bottom.stl for ASCII facet/vertex patterns
resource: agentmemory://observation/obs_mtadniy4_c40b88717a0d
tags: ["STL file format", "binary vs ASCII STL", "Python regex file inspection", "commandrun"]
timestamp: 2026-08-26T17:38:12.266347+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 4
confidence: 1
---
# Summary

A Python script scanned the first 200KB of two STL attachment files using regex to count facet and vertex lines. Both returned zero matches, indicating they are binary STL files rather than ASCII STL. This matters because subsequent processing must handle binary STL parsing instead of text-based parsing.

## Facts
- cono.stl: 1,383,984 bytes, 0 facets and 0 verts matched by ASCII regex
- standoff_bottom.stl: 413,884 bytes, 0 facets and 0 verts matched by ASCII regex
- Both files appear to be binary STL format, not ASCII STL
- Files located at /Users/davec/.hermes/attachments/

## Concepts
- STL file format
- binary vs ASCII STL
- Python regex file inspection

## Files
- `/Users/davec/.hermes/attachments/cono.stl`
- `/Users/davec/.hermes/attachments/standoff_bottom.stl`

_Importance: 4 · Confidence: 1_
