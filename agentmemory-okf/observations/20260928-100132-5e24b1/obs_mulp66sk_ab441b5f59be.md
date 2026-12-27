---
type: CommandRun
title: Scanned DXF samples for missing previews with splines
description: Checked non-colorized DXF files in ~/Desktop/DXF/Samples/DXF for missing _preview.png when SPLINE, LWPOLYLINE, or POLYLINE exists in modelspace
resource: agentmemory://observation/obs_mulp66sk_ab441b5f59be
tags: ["DXF", "ezdxf", "missing preview images", "SPLINE entities", "LWPOLYLINE entities", "POLYLINE entities", "CAD file auditing", "commandrun"]
timestamp: 2026-09-28T20:25:48.982767+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 4
confidence: 1
---
# Summary

The command audited DXF sample drawings to identify previews that are missing for files containing spline or polyline geometry. It found a large set of 679 affected files, which can help prioritize preview generation or cleanup tasks.

## Facts
- Scanned sorted *.dxf files under ~/Desktop/DXF/Samples/DXF, excluding any file ending in _colorized.dxf.
- Found 679 DXF files with no corresponding _preview.png that contain at least one SPLINE, LWPOLYLINE, or POLYLINE entity in the modelspace.
- The first 10 reported files were B37.dxf, L1.dxf, L10.dxf, L11.dxf, L12.dxf, L13.dxf, L14.dxf, L15.dxf, L16.dxf, and L17.dxf.
- The command exited with code 0.

## Concepts
- DXF
- ezdxf
- missing preview images
- SPLINE entities
- LWPOLYLINE entities
- POLYLINE entities
- CAD file auditing

## Files
- `~/Desktop/DXF/Samples/DXF/B37.dxf`
- `~/Desktop/DXF/Samples/DXF/L1.dxf`
- `~/Desktop/DXF/Samples/DXF/L10.dxf`

_Importance: 4 · Confidence: 1_
