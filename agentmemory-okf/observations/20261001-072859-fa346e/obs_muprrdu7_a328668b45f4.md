---
type: FileRead
title: Read multiboard.lua main generation entry (lines 150-208)
description: Plate assembly, volume subtraction, preset layer_gcode, and summary print
resource: agentmemory://observation/obs_muprrdu7_a328668b45f4
tags: ["PrusaSlicer plugin", "Lua geometry generation", "layer_gcode fan ramp", "fileread"]
timestamp: 2026-10-01T16:49:21.868456+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

Read the tail of multiboard.lua containing the main generation routine. It parses user params, builds the tile geometry, assembles all subtractive volumes (holes, rails, optional label pocket), creates and registers the plate object, then configures per-layer fan ramp gcode on the print preset and prints a summary.

## Facts
- File: /Users/davec/src/prusaslicer-plugins/com.davec.multiboard/multiboard.lua (208 lines total)
- Validates active bed via api.project:current_bed(); errors if none
- Params parsed into table p: tile_size (200), thickness (6.2), sides (min 3), hole_pitch (20), hole_dia (3.2), hole_inset (6), rail_count (0), rail_len (20), rail_width (10), rail_depth (3), label_w/label_h (0)
- Tile computed via geometry.build_tile(p); holes/rails consumed to build subtractive volumes
- Subtractive volumes: make_through_hole per hole, make_rail_pocket per rail, optional make_label_pocket when label_w and label_h > 0 (depth 0.6)
- Plate definition created via make_plate_def(geometry, p); volumes assigned to def.other_volumes; added with api.project:add_object(def)
- Preset layer_gcode set via macros.build_layer_gcode with fan ramp from thickness to thickness*6, optional marker_every from params.layer_marker
- Final print summarizes sides, flat-to-flat size, hole count, rail count

## Concepts
- PrusaSlicer plugin
- Lua geometry generation
- layer_gcode fan ramp

## Files
- `/Users/davec/src/prusaslicer-plugins/com.davec.multiboard/multiboard.lua`

_Importance: 5 · Confidence: 1_
