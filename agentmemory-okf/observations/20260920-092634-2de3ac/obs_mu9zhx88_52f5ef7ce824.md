---
type: file_write
title: Created Sample.dxf CAD fixture
description: Wrote a 724-byte ASCII DXF drawing fixture for tests
resource: agentmemory://observation/obs_mu9zhx88_52f5ef7ce824
tags: ["DXF", "AutoCAD R12 ASCII DXF", "CAD fixture", "LWPOLYLINE", "DXF layers", "file_write"]
timestamp: 2026-09-20T15:41:38.550170+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 3
confidence: 1
---
# Summary

A minimal CAD fixture was created to support DXF parsing or drawing tests. The file defines basic layers, outline geometry, hole circles, a polygonal outline, and sample text.

## Facts
- Wrote file to /Users/davec/Work/spotlights/DXF/Fixtures/Sample.dxf; 724 bytes written, dirs_created true, verified true, lint skipped because no linter for .dxf files.
- DXF uses version code AC1009 with header $INSUNITS 4, $EXTMIN 0.0,0.0 and $EXTMAX 120.0,80.0.
- Defines layers OUTLINE with color 5 and HOLES with color 1, both using linetype CONTINUOUS.
- Contains four OUTLINE LINE entities forming a rectangle from (10,10) to (110,70), two HOLES CIRCLE entities at (35,40) and (85,40) with radius 12, one OUTLINE LWPOLYLINE with 4 vertices and closed flag 1 at (45,20), (75,20), (60,32), and repeated (45,20), and one OUTLINE TEXT entity at (45,60) with height 6 and content SAMPLE PLATE.

## Concepts
- DXF
- AutoCAD R12 ASCII DXF
- CAD fixture
- LWPOLYLINE
- DXF layers

## Files
- `/Users/davec/Work/spotlights/DXF/Fixtures/Sample.dxf`

_Importance: 3 · Confidence: 1_
