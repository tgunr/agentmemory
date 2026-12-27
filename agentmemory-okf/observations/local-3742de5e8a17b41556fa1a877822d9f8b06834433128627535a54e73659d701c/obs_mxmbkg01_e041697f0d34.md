---
type: CommandRun
title: vect.py failed: ezdxf add_spline unexpected control_points
description: DXF spline export crashed while processing contours
resource: agentmemory://observation/obs_mxmbkg01_e041697f0d34
tags: ["ezdxf", "DXF spline", "SVG to DXF conversion", "API compatibility", "commandrun"]
timestamp: 2026-12-13T20:51:52.705526+00:00
source: agentmemory
session_id: local-3742de5e8a17b41556fa1a877822d9f8b06834433128627535a54e73659d701c
importance: 5
confidence: 1
---
# Summary

vect.py successfully parsed SVG-like contour data and computed geometry, but failed during DXF spline creation because ezdxf's add_spline API does not accept control_points as a keyword argument. The failure occurs in main() at line 88 of /private/tmp/lp5/vect.py, so spline export must be adjusted to the installed ezdxf API.

## Facts
- Command: cd /tmp/lp5 && uv run -q --with ezdxf --with svg.path python vect.py
- Processed 299 contours and 3499 segments; bbox 3366.0x660.0 px at 0.11884 mm/px, equivalent to 400.00x78.43 mm
- Crash in /private/tmp/lp5/vect.py at line 88 while calling msp.add_spline(control_points=ctrl, knots=knots, degree=3, dxfattribs={'layer': 'layer 1', 'color': 256})
- TypeError: CreatorInterface.add_spline() got an unexpected keyword argument 'control_points'
- Exit status reported by tail was 0, but output contains failure indicators; command should be rerun without pipe for real exit code

## Concepts
- ezdxf
- DXF spline
- SVG to DXF conversion
- API compatibility

## Files
- `/private/tmp/lp5/vect.py`

_Importance: 5 · Confidence: 1_
