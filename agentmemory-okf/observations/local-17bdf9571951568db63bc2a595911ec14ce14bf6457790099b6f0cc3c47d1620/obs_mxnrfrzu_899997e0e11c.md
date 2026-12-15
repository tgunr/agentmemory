---
type: CommandRun
title: Debug ezdxf spline flattening behavior
description: Comparing ezpath.make_path vs construction_tool flattening
resource: agentmemory://observation/obs_mxnrfrzu_899997e0e11c
tags: ["ezdxf", "spline flattening", "BSpline", "path approximation", "commandrun"]
timestamp: 2026-12-14T21:03:55.002962+00:00
source: agentmemory
session_id: local-17bdf9571951568db63bc2a595911ec14ce14bf6457790099b6f0cc3c47d1620
importance: 5
confidence: 1
---
# Summary

A diagnostic script was run to compare how ezdxf's path module and the spline's own construction tool handle flattening. There is a significant discrepancy in point density, where ezpath fails to capture the spline complexity compared to the BSpline construction tool.

## Facts
- Input file: Samples/111.dxf
- Entity type: SPLINE (degree 3, 16 control points, closed)
- ezpath.make_path(e).flattening(0.001) returns only 5 points
- e.construction_tool().flattening(0.02) returns 17 points (BSpline)

## Concepts
- ezdxf
- spline flattening
- BSpline
- path approximation

## Files
- `~/Desktop/DXF/Samples/111.dxf`

_Importance: 5 · Confidence: 1_
