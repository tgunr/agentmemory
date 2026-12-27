---
type: file_edit
title: Added inset_from_poly geometry tests
description: Patch added assertions for polygon inset sign convention to test_geometry.lua
resource: agentmemory://observation/obs_mupotfj2_1fd01ecc46e6
tags: ["Lua geometry tests", "polygon inset distance", "clearance sign convention", "unit assertions", "file_edit"]
timestamp: 2026-10-01T15:26:58.523215+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

A test block was inserted to verify the sign convention of geo.inset_from_poly, preventing inverted clearance checks. The patch covers an octagonal polygon and a square, checking positive inside values, negative outside values, and half-side distance at the centre. This makes a subtle geometry bug easier to catch.

## Facts
- Patched /Users/davec/src/prusaslicer-plugins/com.davec.multiboard/tools/test_geometry.lua before the existing print("build_tile") line.
- Added a Lua do block that prints "inset_from_poly" and tests geo.inset_from_poly behavior.
- Tests an 8-point ngon of radius 200 and asserts centre inset is near 100 at (0, 0).
- Asserts a point just inside a flat at y=-94 is positive and just outside at y=-106 is negative, documenting positive-inside and negative-outside sign convention.
- Asserts point (200, 0) outside the octagonal ngon is negative.
- Adds a square test using geo.ngon_points(4, 100) and asserts centre inset equals half the side, 50, within 0.01.
- Patch reported success; lint was skipped because no linter exists for .lua files.

## Concepts
- Lua geometry tests
- polygon inset distance
- clearance sign convention
- unit assertions

## Files
- `/Users/davec/src/prusaslicer-plugins/com.davec.multiboard/tools/test_geometry.lua`

_Importance: 5 · Confidence: 1_
