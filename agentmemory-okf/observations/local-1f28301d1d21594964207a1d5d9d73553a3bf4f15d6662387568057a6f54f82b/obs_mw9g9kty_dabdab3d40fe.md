---
type: FileRead
title: Read DXF entity shape tessellation logic in DXFFile.swift
description: Inspected lines 200-300 covering entity code parsing and shapes() conversion for SPLINE, polyline, LINE, CIRCLE, ARC, ELLIPSE
resource: agentmemory://observation/obs_mw9g9kty_dabdab3d40fe
tags: ["DXF parsing", "group codes", "entity tessellation", "ELLIPSE sampling", "SPLINE tessellation", "polyline bulge", "QuickLook preview", "Swift CoreGraphics", "fileread"]
timestamp: 2026-11-09T16:02:41.202662+00:00
source: agentmemory
session_id: local-1f28301d1d21594964207a1d5d9d73553a3bf4f15d6662387568057a6f54f82b
importance: 5
confidence: 1
---
# Summary

The read reveals the entity-parsing and geometry-conversion core of DXFFile.swift for the QuickLook DXF viewer. It shows how raw DXF group codes map to points/angles and how each entity type is tessellated into DXFShape point arrays, with spline and polyline handled by dedicated tessellator helpers and primitives sampled analytically. This is important context for any rendering, geometry, or DXF parsing work in the project.

## Facts
- ARC parsing reads group codes 20 (center y with lastX), 40 (radius), 50 (startAngle), 51 (endAngle); ELLIPSE reads 10/20 (center), 11/21 (major axis vector), 40 (ratio), 41 (paramStart), 42 (paramEnd)
- Default entity parsing handles codes 10 and 20 to capture a point into pts
- shapes() switches on entity type: SPLINE uses SplineTessellator (weights, knots, degree, closed = flags & 1 != 0), LWPOLYLINE/POLYLINE use PolylineTessellator with bulges
- LINE requires exactly 2 points; CIRCLE requires 1 center point and radius > 0 and samples 0 to 360 degrees
- ARC adjusts endAngle += 360 when end <= startAngle; returns closed: false
- ELLIPSE computes semi-major a = hypot(major.x, major.y), semi-minor b = a * ratio (defaults ratio to 1 when 0), rotation = atan2(major.y, major.x), samples 96 steps, and sets closed when |(paramEnd - paramStart) - 2π| < 0.01
- circle() helper samples steps = max(12, min(360, Int(abs(span) / 2))) points converting degrees to radians

## Concepts
- DXF parsing
- group codes
- entity tessellation
- ELLIPSE sampling
- SPLINE tessellation
- polyline bulge
- QuickLook preview
- Swift CoreGraphics

## Files
- `~/Desktop/DXF/QuickLook/Shared/DXFFile.swift`

_Importance: 5 · Confidence: 1_
