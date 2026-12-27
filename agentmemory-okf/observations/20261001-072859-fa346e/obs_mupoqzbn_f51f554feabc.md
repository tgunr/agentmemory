---
type: file_edit
title: Add inset_from_poly convex-polygon clearance helper
description: geometry.lua gains signed inside distance for polygon outlines
resource: agentmemory://observation/obs_mupoqzbn_f51f554feabc
tags: ["signed distance", "convex polygon", "geometry utilities", "file_edit"]
timestamp: 2026-10-01T15:25:04.208968+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

A convex-polygon inset helper was added to the geometry module. It computes signed clearance from a point to the nearest polygon edge, allowing features to be kept away from rims for arbitrary supported polygons.

## Facts
- Modified /Users/davec/src/prusaslicer-plugins/com.davec.multiboard/lib/geometry.lua
- Added local function inset_from_poly(poly, x, y)
- Returns the minimum perpendicular distance to polygon edges, positive when the point is inside
- Uses cross-product distance per edge and assumes convex polygons (squares through hexagons)
- Exposed as M.inset_from_poly

## Concepts
- signed distance
- convex polygon
- geometry utilities

## Files
- `/Users/davec/src/prusaslicer-plugins/com.davec.multiboard/lib/geometry.lua`

_Importance: 5 · Confidence: 1_
