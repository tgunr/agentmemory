---
type: CommandRun
title: Examined update_object_from_def implementation in ProjectApi.cpp
description: Git show of HEAD version of Slic3r Lua project API C++ source
resource: agentmemory://observation/obs_mupqsvfo_e72898c14958
tags: ["C++ Lua bindings", "sol2 library", "ModelObject settings update", "Slic3r Lua API", "commandrun"]
timestamp: 2026-10-01T16:22:31.711989+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

A terminal command searched the git history of ProjectApi.cpp for the update_object_from_def function. The output revealed how Lua-defined object parameters are applied to a C++ Domain::ModelObject via sol2 table iteration, with error logging for unknown parameters. This matters because it shows the mechanism by which Lua scripts configure 3D model object settings in the Slic3r codebase.

## Facts
- Function update_object_from_def defined at line 257 of src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp
- Function signature: void update_object_from_def(Domain::ModelObject& mo, const sol::table& def)
- Reads def["object_params"] Lua table and iterates key-value pairs via sol::table::for_each
- Calls set_param(settings, name, val) for each parameter; logs SPDLOG_ERROR if parameter not found
- Related function add_volume_to_object at line 274 handles mesh volumes from Lua definitions
- update_object_from_def is called at line 330 alongside update_volume_from_def during object construction
- Code handles other_volumes (line 333), sort_volumes, invalidate_bounding_box, and center_at transformation (lines 342-350)

## Concepts
- C++ Lua bindings
- sol2 library
- ModelObject settings update
- Slic3r Lua API

## Files
- `src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp`

_Importance: 5 · Confidence: 1_
