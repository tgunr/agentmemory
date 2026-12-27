---
type: FileRead
title: Read multiboard.lua (lines 100-159): label pocket helper, plugin info/params, execute start
description: PrusaSlicer plugin for generating Multiboard tiles
resource: agentmemory://observation/obs_muprr4ta_d77eedb5e9f8
tags: ["PrusaSlicer plugin", "Multiboard tile generator", "Lua params normalization", "fileread"]
timestamp: 2026-10-01T16:49:10.169684+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 4
confidence: 1
---
# Summary

Read the middle section of multiboard.lua showing the label pocket helper, the plugin registration info with all user-facing parameters, and the beginning of execute() where params are normalized and bed is acquired.

## Facts
- File: /Users/davec/src/prusaslicer-plugins/com.davec.multiboard/multiboard.lua (204 lines total)
- make_label_pocket(params, l) creates a negative VolumeType cube mesh (l.w x l.h x l.depth+1) positioned at x=-l.w/2, y=-(l.inradius - params.hole_inset) - l.h/2, z=params.thickness - l.depth
- Plugin info.id = "tile" (short suffix; PluginBundle prefixes with manifest.id, so full id is com.davec.multiboard.tile)
- Plugin type = "project.plugin", title = "Generate Multiboard tile", menu = "Generators/Multiboard tile"
- Params: tile_size (float, default 200), thickness (float, 6.2), sides (int, 8), hole_pitch (float, 20), hole_dia (float, 3.2), hole_inset (float, 6), rail_count (int, 4), rail_len (float, 20), rail_width (float, 10), rail_depth (float, 3), label_w (float, 40), label_h (float, 12), use_fan_ramp (bool, true), layer_marker (int, 10)
- execute(params) initializes geometry and macro_mod, gets current bed (errors if none), and begins normalizing params with tonumber/math.max/math.floor

## Concepts
- PrusaSlicer plugin
- Multiboard tile generator
- Lua params normalization

## Files
- `/Users/davec/src/prusaslicer-plugins/com.davec.multiboard/multiboard.lua`

_Importance: 4 · Confidence: 1_
