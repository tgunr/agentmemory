---
type: CommandRun
title: Read ProjectApi.cpp Lua binding definitions
description: sed lines 830-905 of /tmp/PS/src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp
resource: agentmemory://observation/obs_mupp08fn_336ea423335c
tags: ["sol2 Lua C++ binding", "Slic3r / PrusaSlicer Lua plugin API", "Lua usertype registration", "commandrun"]
timestamp: 2026-10-01T15:32:15.920261+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 4
confidence: 1
---
# Summary

A terminal command extracted lines 830-905 of ProjectApi.cpp, revealing the sol2 C++ to Lua bindings for the slicer's project API. The excerpt documents Lua shape/volume/object definition classes and registers ProjectApi methods (add_object, insert_layer_custom_gcode, clear_layer_custom_steps, current_bed) plus the global api module with a project sub-table. This shows how the slicer exposes scene manipulation to Lua slice plugins.

## Facts
- Command ran in /tmp/PS: sed -n '830,905p' src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp
- ProjectLuaApi bound as sol2 usertype "ProjectApi" with sol::no_constructor
- Exposed methods: add_object(def), insert_layer_custom_gcode(bed_inst_ref, z_depth, gcode), clear_layer_custom_steps(bed_inst_ref), current_bed()
- Lua documentation annotations used: --@class Vector3Shape, VolumeDefinition, ObjectDefinition, ProjectApi; --@field, --@param, --@return, --@type, --@module
- Global api table created via state["api"].get_or_create<sol::table>(); api["project"] assigned a ProjectLuaApi(m_project_interactor, selected_project_id())
- Excerpt ends with add_object cube mesh docs: width/height/depth [mm]

## Concepts
- sol2 Lua C++ binding
- Slic3r / PrusaSlicer Lua plugin API
- Lua usertype registration

## Files
- `/tmp/PS/src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp`

_Importance: 4 · Confidence: 1_
