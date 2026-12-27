---
type: FileRead
title: Read multiboard.lua lines 150-163 in PrusaSlicer plugin
description: File read truncated at line 163 of 174, offset=164 needed for remainder
resource: agentmemory://observation/obs_mupp90kp_9c9854a08d38
tags: ["PrusaSlicer Lua plugin", "layer_gcode template", "api.project:add_object", "fileread"]
timestamp: 2026-10-01T15:39:05.636618+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 3
confidence: 1
---
# Summary

Read a portion of the PrusaSlicer multiboard.lua plugin showing object creation and layer G-code preset configuration. The file is 174 lines total but only lines 150-163 were returned, requiring offset=164 to read the remainder. This reveals how the plugin registers plate meshes and injects per-layer G-code macros.

## Facts
- Path: /Users/davec/src/prusaslicer-plugins/com.davec.multiboard/multiboard.lua
- Total lines: 174, file size: 7882 bytes
- Lines 150-163 shown, truncated=true, next offset=164
- Code adds object via api.project:add_object(def) with mesh and other_volumes
- layer_gcode preset set via bed:print_presets() and preset:set("layer_gcode", ...)

## Concepts
- PrusaSlicer Lua plugin
- layer_gcode template
- api.project:add_object

## Files
- `/Users/davec/src/prusaslicer-plugins/com.davec.multiboard/multiboard.lua`

_Importance: 3 · Confidence: 1_
