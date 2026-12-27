---
type: CommandRun
title: Inspected current_bed() in ProjectApi.cpp via git show
description: Examined HEAD version of Slic3r Lua project API binding
resource: agentmemory://observation/obs_mupqsqso_4ec65f704326
tags: ["C++ Lua binding", "sol2 usertype", "Slic3r project API", "bed selection", "commandrun"]
timestamp: 2026-10-01T16:22:25.700584+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 3
confidence: 1
---
# Summary

Retrieved the current_bed() function definition and its Lua binding from the Git HEAD version of ProjectApi.cpp. The function exposes the last selected bed instance to Lua scripts via the sol2 binding, registered as a method on the ProjectApi usertype. This is relevant for understanding how slice/print plugins access the active bed through the API.

## Facts
- Command: git show HEAD:src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp | grep -n -A22 'current_bed'
- File path: src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp
- current_bed() defined at lines 408-413, returns BedInstRef
- Implementation retrieves last_selected_bed() from project_interactor.scene_interactor().bed_selection(project_id)
- Bound to Lua sol2 usertype at line 885: "current_bed", &ProjectLuaApi::current_bed

## Concepts
- C++ Lua binding
- sol2 usertype
- Slic3r project API
- bed selection

## Files
- `src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp`

_Importance: 3 · Confidence: 1_
