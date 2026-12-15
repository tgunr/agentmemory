---
type: CommandRun
title: Run DXF cost/complexity analysis
description: Executing cost/complexity.py on Sample.dxf
resource: agentmemory://observation/obs_mxnr4eku_f1202c45a5fd
tags: ["DXF structure error", "ezdxf", "LWPOLYLINE", "AcDbPolyline", "commandrun"]
timestamp: 2026-12-14T20:55:04.398589+00:00
source: agentmemory
session_id: local-17bdf9571951568db63bc2a595911ec14ce14bf6457790099b6f0cc3c47d1620
importance: 5
confidence: 1
---
# Summary

The attempt to analyze the complexity of Sample.dxf failed because the ezdxf library encountered a structural error in the DXF file. Specifically, an LWPOLYLINE entity is missing its expected 'AcDbPolyline' subclass, indicating a malformed or incompatible DXF file.

## Facts
- Command executed: PY=imgtagplus/.venv/bin/python3 cost/complexity.py Fixtures/Sample.dxf
- Execution failed with ezdxf.lldxf.const.DXFStructureError
- Error details: missing 'AcDbPolyline' subclass in LWPOLYLINE(#None)
- The error originated in ezdxf/entities/lwpolyline.py during load_dxf_attribs

## Concepts
- DXF structure error
- ezdxf
- LWPOLYLINE
- AcDbPolyline

## Files
- `Fixtures/Sample.dxf`
- `cost/complexity.py`

_Importance: 5 · Confidence: 1_
