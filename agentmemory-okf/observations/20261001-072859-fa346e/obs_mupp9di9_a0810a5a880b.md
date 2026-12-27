---
type: file_edit
title: Replaced layer_gcode macro with build_layer_gcode in multiboard.lua
description: PrusaSlicer multiboard plugin Lua file
resource: agentmemory://observation/obs_mupp9di9_a0810a5a880b
tags: ["PrusaSlicer plugin", "layer_gcode macro", "Lua", "multiboard", "file_edit"]
timestamp: 2026-10-01T15:39:22.399382+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

A patch edited multiboard.lua to switch the per-layer GCode macro from macros.layer_gcode to macros.build_layer_gcode, renaming the Z-thickness parameters to fan_z_solid and fan_z_full and dropping the long_retract option. The change aligns the layer GCode template with fan ramp behaviour controlled by params.use_fan_ramp.

## Facts
- Changed macro call from macros.layer_gcode to macros.build_layer_gcode
- Renamed parameter z_solid to fan_z_solid and z_full to fan_z_full
- Removed long_retract = true parameter
- Added comment: Fan ramps from the first solid layer to a height well clear of the plate
- File modified: /Users/davec/src/prusaslicer-plugins/com.davec.multiboard/multiboard.lua
- Patch applied successfully; lint skipped (no linter for .lua files)

## Concepts
- PrusaSlicer plugin
- layer_gcode macro
- Lua
- multiboard

## Files
- `/Users/davec/src/prusaslicer-plugins/com.davec.multiboard/multiboard.lua`

_Importance: 5 · Confidence: 1_
