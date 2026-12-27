---
type: file_edit
title: Updated rail containment and added symmetry checks in test_geometry.lua
description: Replaced bounding-circle rail check with polygon-based overhang check plus origin symmetry
resource: agentmemory://observation/obs_muposalo_e302ea6f6682
tags: ["polygon containment test", "rail symmetry", "tile geometry validation", "Lua test assertions", "file_edit"]
timestamp: 2026-10-01T15:26:05.479371+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

The tile geometry test's rail validation was upgraded to use the same polygon predicate the generator uses (inset_from_poly) instead of an approximate bounding circle, checking all four rail corners for overhang. A new assertion also verifies rails are symmetric about the origin by matching snapped x-coordinates against their negatives.

## Facts
- File modified: /Users/davec/src/prusaslicer-plugins/com.davec.multiboard/tools/test_geometry.lua
- Old check used hypot(r.x, r.y) + r.wid/2 > t.inradius + 1e-6 (bounding circle) and reported "breaches"
- New check tests all 4 corners of each rail via geo.inset_from_poly(t.outline, r.x + c, r.y + c) < 0, reports "overhang"
- Added symmetry check: collects snapped rail x positions (0.001 snap) and verifies each has a negated counterpart
- New assertion messages: "no rail overhangs the plate" and "rail pattern is symmetric"
- Patch applied successfully; no linter available for .lua

## Concepts
- polygon containment test
- rail symmetry
- tile geometry validation
- Lua test assertions

## Files
- `/Users/davec/src/prusaslicer-plugins/com.davec.multiboard/tools/test_geometry.lua`

_Importance: 5 · Confidence: 1_
