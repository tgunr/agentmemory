---
type: CommandRun
title: Inspect ProjectApi.cpp object settings, volume addition, and STL loading
description: Read lines 250-302 of /tmp/PS/src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp
resource: agentmemory://observation/obs_mupoxfhx_e8b71b484e10
tags: ["Slic3r Lua Project API", "object settings update", "model volume addition", "STL loading", "Lua C++ bindings", "commandrun"]
timestamp: 2026-10-01T15:30:05.106246+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 2
confidence: 1
---
# Summary

The tool read a section of Slic3r's Lua Project API implementation. It showed object setting updates, volume addition with type defaults, and STL loading with path resolution and error propagation.

## Facts
- Read lines 250-302 of ProjectApi.cpp using sed in /tmp/PS.
- update_object_from_def iterates def object_params and calls set_param for each object setting; missing settings log SPDLOG_ERROR with a Cannot set object settings not found message.
- add_volume_to_object copies mesh.mesh, checks whether def params are valid, selects Domain::ModelVolumeType::PARAMETER_MODIFIER when params exist and MODEL_PART otherwise via get_or default, calls Biz::Algorithms::ModelObject::add_volume with the moved mesh copy, then calls update_volume_from_def.
- load_stl resolves the path through lua.resolve_file, throws Biz::Lua::LuaException with Cannot safely load file when resolution is empty, calls Biz::load_stl, and throws with ret.error when no value is returned; it returns a Mesh.
- The excerpt shows helper logic for updating object settings, adding volumes with type defaults, and loading STL files in the Lua Project API.

## Concepts
- Slic3r Lua Project API
- object settings update
- model volume addition
- STL loading
- Lua C++ bindings

## Files
- `/tmp/PS/src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp`

_Importance: 2 · Confidence: 1_
