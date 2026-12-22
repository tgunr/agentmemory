---
type: CommandRun
title: Analyzed DXF spline control points with ezdxf
description: Inspected SPLINE entities in /Volumes/design/Etsy/4_longpanel/dxf/1.dxf
resource: agentmemory://observation/obs_mxmbj97j_176df378ac41
tags: ["DXF", "SPLINE", "B-spline", "ezdxf", "clamped knot vector", "control points", "commandrun"]
timestamp: 2026-12-13T20:50:57.247425+00:00
source: agentmemory
session_id: local-3742de5e8a17b41556fa1a877822d9f8b06834433128627535a54e73659d701c
importance: 5
confidence: 1
---
# Summary

Executed a Python script using ezdxf to analyze SPLINE entities in a DXF file. The script counted control points across all splines and inspected the largest one in detail, revealing it is a closed degree-3 B-spline with 436 control points and a clamped knot vector. This matters for understanding the complexity and structure of the spline geometry in the design file.

## Facts
- Ran `uv run -q --with ezdxf python` to read `/Volumes/design/Etsy/4_longpanel/dxf/1.dxf` and query SPLINE entities
- Most common control-point counts: 16 (11 splines), 12 (11 splines), 20 (10 splines), 24 (6 splines), 44 (5 splines), 8 (5 splines), 72 (4 splines), 112 (3 splines), 136 (3 splines), 28 (3 splines)
- Largest spline has 436 control points, 0 fit points, degree 3, closed=True, 440 knots
- First knots show clamped start: four repeated 0.0 values, then repeated 0.00909..., then repeated 0.01818...
- Start and end control points identical at [0.1749 8.4181 0.], confirming closed spline
- Command completed successfully with exit_code 0, duration 375ms

## Concepts
- DXF
- SPLINE
- B-spline
- ezdxf
- clamped knot vector
- control points

## Files
- `/Volumes/design/Etsy/4_longpanel/dxf/1.dxf`

_Importance: 5 · Confidence: 1_
