---
type: file_edit
title: Updated fan_ramp comment in macros.lua
description: PrusaSlicer multiboard plugin Lua macro documentation
resource: agentmemory://observation/obs_muppislb_3d6557c42a4a
tags: ["Lua macros", "PrusaSlicer plugin", "fan ramp", "interpolate_table", "PlaceholderParser.cpp", "file_edit"]
timestamp: 2026-10-01T15:46:41.852502+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 4
confidence: 1
---
# Summary

Edited the comment header of the fan_ramp function in macros.lua to clarify that a plain arithmetic conditional is used rather than interpolate_table(), making it easier to read when debugging profiles in the G-code preview. The edit was a documentation-only change within a comment block; the function signature and logic were untouched.

## Facts
- Modified file: /Users/davec/src/prusaslicer-plugins/com.davec.multiboard/lib/macros.lua
- Replaced comment block above function M.fan_ramp(z_solid, z_full, mid)
- Old comment described interpolate_table() as piecewise-linear documented macro needing no helper config
- New comment explains plain arithmetic conditional (two-step if/elsif chain) is used instead of interpolate_table() for easier debugging in G-code preview
- New note: interpolate_table() is a real macro function (see PlaceholderParser.cpp) if a smoother curve is wanted
- Patch succeeded; lint skipped (no linter for .lua files)
- Warning: file was previously read with offset/limit pagination (partial view)

## Concepts
- Lua macros
- PrusaSlicer plugin
- fan ramp
- interpolate_table
- PlaceholderParser.cpp

## Files
- `/Users/davec/src/prusaslicer-plugins/com.davec.multiboard/lib/macros.lua`

_Importance: 4 · Confidence: 1_
