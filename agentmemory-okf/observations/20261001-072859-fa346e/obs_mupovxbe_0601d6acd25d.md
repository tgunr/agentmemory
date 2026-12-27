---
type: file_edit
title: Add EPS tolerance to corner-fit checks in geometry.lua
description: Fixes rail placement collapsing when rim corners compute a few ulp below target inset
resource: agentmemory://observation/obs_mupovxbe_0601d6acd25d
tags: ["floating-point epsilon tolerance", "Lua", "polyline inset geometry", "rail placement pattern", "Multiboard plugin", "file_edit"]
timestamp: 2026-10-01T15:28:54.887838+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 4
confidence: 1
---
# Summary

A patch introduced a 1e-6 epsilon tolerance into the corner-fit logic of geometry.lua so floating-point rounding at the rim no longer rejects valid rail placements. The change keeps the same four-corner test but compares against inset - EPS, avoiding a pattern collapse caused by a mathematically exact 6 computing slightly below target. The edit is localized to the comparison operators and one new local constant.

## Facts
- Patched /Users/davec/src/prusaslicer-plugins/com.davec.multiboard/lib/geometry.lua adding local EPS = 1e-6 and changing all four >= inset comparisons in fits(cx, cy) to >= inset - EPS.
- The four checks cover corners (cx-hw, cy-hh), (cx+hw, cy-hh), (cx+hw, cy+hh), and (cx-hw, cy+hh) using inset_from_poly on the outline.
- Motivation: exact-on-the-rim corners can compute as 5.9999999999999947 instead of 6, so a strict >= comparison fails and collapses the whole rail pattern.
- Lint was skipped because no linter exists for .lua files.

## Concepts
- floating-point epsilon tolerance
- Lua
- polyline inset geometry
- rail placement pattern
- Multiboard plugin

## Files
- `/Users/davec/src/prusaslicer-plugins/com.davec.multiboard/lib/geometry.lua`

_Importance: 4 · Confidence: 1_
