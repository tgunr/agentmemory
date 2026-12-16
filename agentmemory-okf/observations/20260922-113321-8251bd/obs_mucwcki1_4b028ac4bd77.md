---
type: CommandRun
title: Check macOS Spotlight metadata importers
description: Searching for supported 3D and CAD file format importers
resource: agentmemory://observation/obs_mucwcki1_4b028ac4bd77
tags: ["macOS metadata indexing", "mdimport", "3D file formats", "CAD file support", "commandrun"]
timestamp: 2026-09-22T16:36:48.453666+00:00
source: agentmemory
session_id: 20260922_113321_8251bd
importance: 3
confidence: 0.9
---
# Summary

The user attempted to identify which 3D/CAD file formats (like STL, DXF, OBJ) are indexed by the macOS metadata service. The empty output suggests that none of the queried format-specific importers are currently registered or recognized by mdimport.

## Facts
- Command executed: mdimport -L 2&>1 | grep -i -E "makerlook|atomicgeese|dxf|stl|3mf|ply|obj|asc|xcs|xs" | head -40
- Command returned no output (empty stdout)

## Concepts
- macOS metadata indexing
- mdimport
- 3D file formats
- CAD file support

_Importance: 3 · Confidence: 0.9_
