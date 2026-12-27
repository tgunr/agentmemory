---
type: file_write
title: Created Multiboard PrusaSlicer plugin Lua file
description: Parametric interlocking tile generator with per-layer macros in layer_gcode
resource: agentmemory://observation/obs_mupowu05_2e7b6382b202
tags: ["PrusaSlicer plugin API", "Lua scripting", "Prusa Macro Language", "layer_gcode template", "placeholder parser", "CustomGCode", "parametric 3D geometry", "interlocking tiles", "file_write"]
timestamp: 2026-10-01T15:29:37.250063+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 6
confidence: 1
---
# Summary

A new PrusaSlicer plugin file was written that builds parametric interlocking tiles from a Lua geometry description and installs per-layer print macros. The critical implementation choice is placing macros in the print profile layer_gcode rather than via insert_layer_custom_gcode, because only Template-type GCode passes through placeholder processing. The file was written and verified but lint was skipped due to no Lua linter being configured.

## Facts
- Wrote /Users/davec/src/prusaslicer-plugins/com.davec.multiboard/multiboard.lua (4245 bytes, verified, dirs_created true); lint skipped because no linter exists for .lua files.
- Plugin generates a parametrised interlocking tile: flat-to-flat regular polygon plate with a radial grid of alignment holes, magnet rails recessed into four edges, and an optional label pocket.
- Per-layer print behaviour (fan ramp, long-travel retraction, layer markers) is installed as Prusa Macro Language in the print profile's layer_gcode.
- Key design constraint: api.project:insert_layer_custom_gcode() creates a CustomGCode::Item of Type::Custom, which GCode.cpp emits verbatim; only Type::Template runs through placeholder_parser_process, so macro text sent via the Lua bridge would reach the printer as literal "{layer_num}" text.
- Uses lib.geometry and lib.macros; helpers add_plate (make_prism from tile outline), add_holes (make_cylinder), add_rails (make_cube), and execute(opts).
- execute defaults: tile_size 200, thickness 6.2, sides 8, hole_pitch 20, hole_dia 3.2, hole_inset 6, rail_count 4, rail_len 20, rail_width 10, rail_depth 3, label_w 40, label_h 12.
- Layout tuned for XLIS 5T, 0.6mm nozzle, PETG, 0.2mm layers; macros.layer_gcode called with z_solid = thickness, z_full = thickness * 6, fan = true, marker_every = 10, long_retract = true.

## Concepts
- PrusaSlicer plugin API
- Lua scripting
- Prusa Macro Language
- layer_gcode template
- placeholder parser
- CustomGCode
- parametric 3D geometry
- interlocking tiles
- PETG printing

## Files
- `/Users/davec/src/prusaslicer-plugins/com.davec.multiboard/multiboard.lua`

_Importance: 6 · Confidence: 1_
