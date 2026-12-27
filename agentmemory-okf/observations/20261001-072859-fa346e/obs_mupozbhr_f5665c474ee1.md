---
type: CommandRun
title: ProjectApi.cpp volume addition via Lua API
description: grep output from src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp
resource: agentmemory://observation/obs_mupozbhr_f5665c474ee1
tags: ["Lua API", "Slic3r", "model volume", "ProjectApi.cpp", "commandrun"]
timestamp: 2026-10-01T15:31:33.229245+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

A terminal grep inspected ProjectApi.cpp to locate add_volume_to_object and other_volumes handling. The output shows how Lua object definitions add multiple volumes to a model object: the primary volume is added inline, while optional other_volumes are iterated and each added via add_volume_to_object, followed by volume sorting and bounding box invalidation.

## Facts
- add_volume_to_object(const sol::table& def, Domain::ModelObject& obj) defined at line 274
- Extracts mesh from def["mesh"], copies it, determines volume type (PARAMETER_MODIFIER or MODEL_PART)
- Calls Biz::Algorithms::ModelObject::add_volume(&obj, std::move(mesh_copy), vol_type) then update_volume_from_def(added_vol, def)
- other_volumes field handled at line 333 via def.get<std::optional<sol::table>>("other_volumes")
- When present, iterates with for_each calling add_volume_to_object(def, obj) for each sub-table
- After adding other volumes, calls sort_volumes(&obj) and obj.invalidate_bounding_box()

## Concepts
- Lua API
- Slic3r
- model volume
- ProjectApi.cpp

## Files
- `src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp`

_Importance: 5 · Confidence: 1_
