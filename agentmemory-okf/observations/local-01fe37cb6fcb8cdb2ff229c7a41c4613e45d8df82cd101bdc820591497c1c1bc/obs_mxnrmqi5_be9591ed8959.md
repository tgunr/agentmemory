---
type: CommandRun
title: Run DXF complexity analysis
description: Testing dxf_complexity.py on sample DXF files
resource: agentmemory://observation/obs_mxnrmqi5_be9591ed8959
tags: ["DXF complexity analysis", "ezdxf", "DXFStructureError", "LWPOLYLINE", "commandrun"]
timestamp: 2026-12-14T21:09:19.661307+00:00
source: agentmemory
session_id: local-01fe37cb6fcb8cdb2ff229c7a41c4613e45d8df82cd101bdc820591497c1c1bc
importance: 5
confidence: 1
---
# Summary

The user ran a script to analyze DXF file complexity. While the first file was processed correctly, the second file caused a crash in the ezdxf library due to a structural error in the LWPOLYLINE entity.

## Facts
- Successfully analyzed "Poly Line.dxf" which returned a complexity score of 5.0/100 (SIMPLE).
- "Poly Line.dxf" contains 1 HATCH and 1 LWPOLYLINE entity.
- Analysis of "Sample.dxf" failed with a DXFStructureError.
- Error: ezdxf.lldxf.const.DXFStructureError: missing 'AcDbPolyline' subclass in LWPOLYLINE(#None).

## Concepts
- DXF complexity analysis
- ezdxf
- DXFStructureError
- LWPOLYLINE

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_f54812bc/dxf_complexity.py`
- `/Users/davec/Desktop/DXF/Samples/Poly Line.dxf`
- `/Users/davec/Desktop/DXF/Fixtures/Sample.dxf`

_Importance: 5 · Confidence: 1_
