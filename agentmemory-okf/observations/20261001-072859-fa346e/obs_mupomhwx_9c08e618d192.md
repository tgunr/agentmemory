---
type: file_write
title: Write macros.lua for PrusaSlicer Multiboard layer_gcode macros
description: /Users/davec/src/prusaslicer-plugins/com.davec.multiboard/lib/macros.lua
resource: agentmemory://observation/obs_mupomhwx_9c08e618d192
tags: ["PrusaSlicer macros", "layer_gcode", "placeholder_parser_process", "Type::Template vs Type::Custom", "Lua", "file_write"]
timestamp: 2026-10-01T15:21:35.021259+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 6
confidence: 1
---
# Summary

Wrote macros.lua, a Lua module that builds PrusaSlicer macro-language blocks for Multiboard prints. The file documents that layer_gcode must be used rather than insert_layer_custom_gcode() because only Type::Template custom-G-code items run placeholder_parser_process(); Type::Custom items emit {placeholders} as literal text. It provides per-layer fan ramp control, layer numbering markers, Z-hop aware retraction, and a combined layer_gcode body assembler.

## Facts
- Wrote /Users/davec/src/prusaslicer-plugins/com.davec.multiboard/lib/macros.lua, 4894 bytes
- Directories created: true; file verified: true
- Lint skipped: no linter registered for .lua files
- Implements PrusaSlicer macro-language blocks intended for the layer_gcode print-profile option
- Documents why layer_gcode is used instead of insert_layer_custom_gcode(): Type::Custom items are emitted verbatim and skip placeholder_parser_process()
- layer_gcode runs after every layer and receives layer_num, layer_z, max_layer_z
- Exposes functions: raw, fan_ramp, fan_ramp_simple, layer_marker, zhop_retraction, and a combined assembler

## Concepts
- PrusaSlicer macros
- layer_gcode
- placeholder_parser_process
- Type::Template vs Type::Custom
- Lua

## Files
- `/Users/davec/src/prusaslicer-plugins/com.davec.multiboard/lib/macros.lua`

_Importance: 6 · Confidence: 1_
