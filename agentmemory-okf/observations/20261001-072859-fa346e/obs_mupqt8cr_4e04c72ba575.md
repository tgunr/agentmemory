---
type: FileRead
title: Viewed Slic3r Lua ProjectApi.cpp source via git
description: Read lines 353-410 of ProjectApi.cpp from git HEAD in /tmp/PS
resource: agentmemory://observation/obs_mupqt8cr_4e04c72ba575
tags: ["C++ Lua API bindings", "Slic3r 3D printing", "custom G-code", "model volume", "fileread"]
timestamp: 2026-10-01T16:22:48.454524+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 4
confidence: 1
---
# Summary

Read C++ source lines 353-410 from ProjectApi.cpp via git show, revealing Lua API binding implementations for model volume creation and custom G-code management in Slic3r's 3D printing slicer.

## Facts
- Command ran: git show HEAD:src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp | sed -n '353,410p'
- Code includes add_volume() function creating Domain::ModelVolume from Mesh using Biz::Algorithms::ModelVolume::construct_ptr
- clear_layer_custom_steps() clears inst->custom_gcode->gcodes for a BedInstance and throws LuaException on invalid reference
- insert_layer_custom_gcode() inserts Domain::CustomGCode::Item with print_z, type Custom, extruder 1, and extra gcode string
- current_bed() function begins at end of excerpt, returning BedInstRef
- Source file path: src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp

## Concepts
- C++ Lua API bindings
- Slic3r 3D printing
- custom G-code
- model volume

## Files
- `src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp`

_Importance: 4 · Confidence: 1_
