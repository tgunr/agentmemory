---
type: CommandRun
title: Fetch PrusaSlicer Lua API paths from GitHub repo tree
description: Downloaded ProjectApi.hpp and queried the PrusaSlicer master tree to locate Lua engine files
resource: agentmemory://observation/obs_mupob4z3_7ff595698b23
tags: ["PrusaSlicer", "Lua API", "ProjectApi", "LuaEngine", "GitHub API tree", "curl", "commandrun"]
timestamp: 2026-10-01T15:12:45.035937+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 3
confidence: 1
---
# Summary

A terminal command retrieved a PrusaSlicer header and listed repository paths for ProjectApi and LuaEngine. The results show the Lua API files live under both slic3r-biz-lua and slic3r-shared directories, which helps locate the relevant source for Lua scripting support.

## Facts
- curl saved ProjectApi.hpp content to /tmp/insert.cpp
- GitHub API recursive tree for prusa3d/PrusaSlicer master saved to /tmp/tree.json
- grep matched paths containing ProjectApi or LuaEngine, yielding 4 files
- Command exited with code 0 and no error

## Concepts
- PrusaSlicer
- Lua API
- ProjectApi
- LuaEngine
- GitHub API tree
- curl

## Files
- `/tmp/insert.cpp`
- `/tmp/tree.json`
- `src/slic3r-biz-lua/include/Slic3r/Biz/Lua/LuaEngine.hpp`
- `src/slic3r-biz-lua/src/Slic3r/Biz/Lua/LuaEngine.cpp`
- `src/slic3r-shared/include/Slic3r/App/Lua/ProjectApi.hpp`
- `src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp`

_Importance: 3 · Confidence: 1_
