---
type: Error
title: inset_from_poly returns negative for interior points
description: Lua geometry module test in com.davec.multiboard
resource: agentmemory://observation/obs_mupot2hy_8ffc2ddb3184
tags: ["signed distance function", "point-in-polygon", "geometry inset calculation", "error"]
timestamp: 2026-10-01T15:26:41.635626+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 7
confidence: 1
---
# Summary

The test reveals that inset_from_poly has an inverted sign convention: interior points yield negative values and exterior points yield more negative values, whereas the function should return positive distances inside the polygon. This indicates the signed distance calculation negates the result or uses the wrong winding/inside test.

## Facts
- ngon_points(8,200) produces regular octagon with circumradius 200 and inradius 100
- inset_from_poly(oct,0,0) returned -100 but expected ~+100 (origin is inside)
- inset_from_poly(oct,95,0) returned -195 but expected positive (point inside)
- inset_from_poly(oct,200,0) returned -300 (outside, negative expected)
- inset_from_poly(oct,0,-89) returned -189 but expected ~+11
- inset_from_poly(oct,0,-94) returned -194 but expected ~+6
- All results are negative of expected signed distance; sign convention is inverted

## Concepts
- signed distance function
- point-in-polygon
- geometry inset calculation

## Files
- `~/src/prusaslicer-plugins/com.davec.multiboard/lib/geometry.lua`

_Importance: 7 · Confidence: 1_
