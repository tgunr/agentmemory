---
type: FileRead
title: Read ProjectLuaApi add_object implementation
description: App/Lua/ProjectApi.cpp lines 300-359
resource: agentmemory://observation/obs_mupowznv_020d23c16762
tags: ["Lua C++ bindings via sol2", "Project API", "Scene interactor object creation", "Model volume sorting and bounding box invalidation", "Transformation matrix and offset centering", "fileread"]
timestamp: 2026-10-01T15:29:44.583952+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 2
confidence: 1
---
# Summary

Inspected the Lua project API bridge to understand how scripted mesh definitions become scene objects. The add_object path shows how mesh, volumes, and bed-based centering are applied before the new object is selected and returned.

## Facts
- ProjectLuaApi struct holds a Biz::ProjectInteractor reference and a size_t project_id.
- add_object takes a sol::table definition with a "mesh" key and creates a ModelElement via scene_interactor.new_object_from_mesh.
- When bed selection is non-empty, the bed instance is found and its center transformed with the bed matrix to compute center_at at z=0.
- The update callback applies update_object_from_def and update_volume_from_def, handles optional "other_volumes" by adding each volume and calling Biz::Algorithms::ModelObject::sort_volumes plus invalidate_bounding_box.
- If center_at is set, the object is recentered by computing exact bounding box center with z=0 and offsetting the front instance transformation.
- The function returns a ModelElement with project_id and the first selected element.

## Concepts
- Lua C++ bindings via sol2
- Project API
- Scene interactor object creation
- Model volume sorting and bounding box invalidation
- Transformation matrix and offset centering

## Files
- `/tmp/PS/src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp`

_Importance: 2 · Confidence: 1_
