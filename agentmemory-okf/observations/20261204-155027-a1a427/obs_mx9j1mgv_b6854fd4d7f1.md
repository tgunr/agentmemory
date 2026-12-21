---
type: file_edit
title: Add DXF polyline width detection to audit script
description: hermes-verify-panel-audit-dxf.py
resource: agentmemory://observation/obs_mx9j1mgv_b6854fd4d7f1
tags: ["DXF file parsing", "polyline width detection", "code patching", "file_edit"]
timestamp: 2026-12-04T22:00:11.263039+00:00
source: agentmemory
session_id: 20261204_155027_a1a427
importance: 5
confidence: 1
---
# Summary

A code patch modified the DXF audit script to detect polylines with width or thickness before curve processing. The new logic inspects LWPOLYLINE and POLYLINE entity properties including default widths, vertex widths, and thickness, then records matching entity type and handle pairs. The patch applied successfully with no lint errors.

## Facts
- Patch inserted two lines at line 83 of /private/tmp/hermes-verify-panel-audit-dxf.py
- Added has_width logic checking LWPOLYLINE e.has_width, POLYLINE is_2d_polyline with default_start_width/default_end_width/vertex widths, and thickness
- Entities with width or non-zero thickness are appended to width_or_thickness list as "type handle"
- Patch tool returned status ok, lint ok, files_modified: [/private/tmp/hermes-verify-panel-audit-dxf.py]

## Concepts
- DXF file parsing
- polyline width detection
- code patching

## Files
- `/private/tmp/hermes-verify-panel-audit-dxf.py`

_Importance: 5 · Confidence: 1_
