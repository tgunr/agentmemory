---
type: CommandRun
title: Multiboard Lua geometry smoke test
description: Validated geometry.build_tile output for a 200 mm octagonal plate
resource: agentmemory://observation/obs_mupotlfg_140fa97b716c
tags: ["Lua geometry module", "Multiboard plugin", "parametric tile generation", "hole and rail layout", "commandrun"]
timestamp: 2026-10-01T15:27:06.169065+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 6
confidence: 1
---
# Summary

A Lua smoke test exercised the Multiboard geometry module to generate a 200 mm octagonal tile with specified holes and rails. The result showed 25 holes and only 4 rails even though rail_count was 6, and the reported minimum hole rim clearance was much larger than the requested inset, so these outputs may warrant investigation.

## Facts
- Ran in ~/src/prusaslicer-plugins/com.davec.multiboard using Lua with package.path including ./lib/?.lua.
- Called geometry.build_tile with tile_size=200, thickness=6.2, sides=8, hole_pitch=20, hole_dia=3.2, hole_inset=6, rail_count=6, rail_len=20, rail_width=10, rail_depth=3, label_w=40, label_h=12.
- Output reported plate 200mm octagon with inradius 100.0, 25 holes, and 4 rails.
- Rail x range was -89.0 .. 89.0.
- Minimum hole rim clearance was 41.83 mm despite hole_inset=6.
- Command exited with code 0 and no error output.

## Concepts
- Lua geometry module
- Multiboard plugin
- parametric tile generation
- hole and rail layout

## Files
- `~/src/prusaslicer-plugins/com.davec.multiboard/lib/geometry.lua`

_Importance: 6 · Confidence: 1_
