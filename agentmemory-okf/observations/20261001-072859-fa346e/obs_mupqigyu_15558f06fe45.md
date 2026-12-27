---
type: FileRead
title: Read PrusaSlicer multiboard plugin source (partial)
description: multiboard.lua lines 70-151: negative volume cutters and plugin parameters
resource: agentmemory://observation/obs_mupqigyu_15558f06fe45
tags: ["PrusaSlicer Lua plugin", "Negative volume boolean operations", "multiboard tile generation", "fileread"]
timestamp: 2026-10-01T16:14:26.403604+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 4
confidence: 1
---
# Summary

Read lines 70-151 of multiboard.lua, revealing the Negative-volume boolean cutters (through holes, rail pockets, label pockets) and the plugin metadata/parameter declarations used by the PrusaSlicer project plugin. The execute() function begins by validating an active bed and coercing user parameters with defaults. This establishes how the plugin constructs subtractive geometry for multiboard tiles.

## Facts
- make_through_hole (lines 77-83) returns a Negative cylinder volume translated to z = -params.thickness so it overshoots both plate faces
- make_rail_pocket (lines 88-100) returns a Negative cube overshooting upward by 1mm and half-shifted in XY because make_cube is origin-anchored
- make_label_pocket (lines 102-112) returns a Negative cube for label pockets positioned at z = params.thickness - l.depth
- Plugin metadata: id = com.davec.multiboard.tile, type = project.plugin, title = Generate Multiboard tile, menu = Generators/Multiboard tile
- Declared parameters include tile_size (200), thickness (6.2), sides (8), hole_pitch (20), hole_dia (3.2), hole_inset (6), rail_count (4), rail_len (20), rail_width (10), rail_depth (3), label_w (40), label_h (12), use_fan_ramp (true), layer_marker (10)
- execute() (line 137) errors if no active bed exists, then coerces parameters with defaults and validation such as math.max(3, ...) for sides

## Concepts
- PrusaSlicer Lua plugin
- Negative volume boolean operations
- multiboard tile generation

## Files
- `/Users/davec/src/prusaslicer-plugins/com.davec.multiboard/multiboard.lua`

_Importance: 4 · Confidence: 1_
