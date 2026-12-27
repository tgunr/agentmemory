---
type: CommandRun
title: Lua module functions enumerated in macros.lua
description: PrusaSlicer plugin com.davec.multiboard
resource: agentmemory://observation/obs_mupp97ev_770887cf3d9f
tags: ["Lua module pattern", "PrusaSlicer plugin", "GCode macros", "commandrun"]
timestamp: 2026-10-01T15:39:14.499409+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 3
confidence: 1
---
# Summary

Grep was used to list all functions assigned to module table M and the return statement in macros.lua. This reveals the public API surface of the multiboard plugin's macro helpers, which generate PrusaSlicer GCode for fan ramping, layer markers, z-hop retraction, and layer building.

## Facts
- File: ~/src/prusaslicer-plugins/com.davec.multiboard/lib/macros.lua
- Module table M exposes: format_num (line 29), fan_ramp (line 40), fan_ramp_simple (line 59), layer_marker (line 73), zhop_retraction (line 88), build_layer_gcode (line 113)
- Module returns M at line 131

## Concepts
- Lua module pattern
- PrusaSlicer plugin
- GCode macros

## Files
- `~/src/prusaslicer-plugins/com.davec.multiboard/lib/macros.lua`

_Importance: 3 · Confidence: 1_
