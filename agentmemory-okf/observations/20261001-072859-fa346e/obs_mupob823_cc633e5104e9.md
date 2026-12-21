---
type: CommandRun
title: PrusaSlicer Lua API grep results
description: Downloaded ProjectApi.cpp and inspected Lua binding declarations
resource: agentmemory://observation/obs_mupob823_cc633e5104e9
tags: ["PrusaSlicer Lua API", "ProjectLuaApi", "sol::table bindings", "custom G-code layer injection", "add_object", "BedInstRef", "commandrun"]
timestamp: 2026-10-01T15:12:49.030487+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 4
confidence: 1
---
# Summary

A terminal command fetched the PrusaSlicer ProjectApi.cpp source and searched for Lua API methods. The results identify how objects are added and how custom per-layer G-code can be inserted through the Project Lua API.

## Facts
- Command downloaded raw PrusaSlicer master ProjectApi.cpp to /tmp/PA2.cpp and ran grep for API-related symbols.
- add_object is declared at line 308 as ModelElement add_object(const sol::table& def).
- insert_layer_custom_gcode is declared at line 389 as void insert_layer_custom_gcode(const BedInstRef& bed_inst_ref, double z_depth, const std::string& gcode).
- Documentation comments at lines 865 and 871 show ProjectApi:add_object(def) and ProjectApi:insert_layer_custom_gcode(bed_inst_ref, z_depth, gcode).
- Lua registration lines 882-885 include add_object, insert_layer_custom_gcode, clear_layer_custom_steps, and current_bed.
- Command exited with code 0.

## Concepts
- PrusaSlicer Lua API
- ProjectLuaApi
- sol::table bindings
- custom G-code layer injection
- add_object
- BedInstRef

## Files
- `/tmp/PA2.cpp`

_Importance: 4 · Confidence: 1_
