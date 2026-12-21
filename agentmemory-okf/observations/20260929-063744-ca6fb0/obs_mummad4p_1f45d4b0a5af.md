---
type: CommandRun
title: DXF geometry validation counts: 2217 ok, 352 short, 1 zero-area
description: Inline Python script parses SPLINE/LWPOLYLINE/POLYLINE entities from DXF and checks area/size
resource: agentmemory://observation/obs_mummad4p_1f45d4b0a5af
tags: ["DXF parsing", "ezdxf", "shoelace area formula", "SPLINE flattening", "LWPOLYLINE", "POLYLINE", "degenerate geometry", "geometry validation", "commandrun"]
timestamp: 2026-09-29T11:52:51.191330+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 4
confidence: 1
---
# Summary

A diagnostic Python script using ezdxf and numpy parsed the modelspace of monsterypodkladki.dxf, extracting points from SPLINE, LWPOLYLINE, and POLYLINE entities and validating them by point count and nonzero area. Out of the evaluated geometry, 2217 entities were valid, 352 had fewer than 3 points, and 1 was degenerate with zero area, indicating the file is mostly valid with a notable set of undersized paths worth checking downstream.

## Facts
- Target file: /Volumes/davec/3cl/design/monsterypodkladki.dxf
- SPLINE entities flattened with tolerance 0.02 before extracting x/y vertices
- LWPOLYLINE vertices read via get_points('xy'); POLYLINE via vertex dxf.location
- Area computed with a shoelace-style formula: 0.5*abs(dot(x, roll(y,1)) - dot(y, roll(x,1)))
- Entities with fewer than 3 points counted as 'short(<3pts)'
- Result: {'ok': 2217, 'short(<3pts)': 352, 'zero-area': 1}
- Exit code 0, no errors

## Concepts
- DXF parsing
- ezdxf
- shoelace area formula
- SPLINE flattening
- LWPOLYLINE
- POLYLINE
- degenerate geometry
- geometry validation

## Files
- `/Volumes/davec/3cl/design/monsterypodkladki.dxf`

_Importance: 4 · Confidence: 1_
