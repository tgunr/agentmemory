---
type: CommandRun
title: Git grep search for PackageRegistry and open_registry
description: Searched slic3r codebase for PackageRegistry usages and open_registry declarations
resource: agentmemory://observation/obs_mupqu11t_bc3555e426e0
tags: ["Lua engine registry", "git grep code search", "C++ method declaration and definition", "commandrun"]
timestamp: 2026-10-01T16:23:25.644442+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 4
confidence: 1
---
# Summary

Ran git grep to locate PackageRegistry usages and open_registry references in the Slic3r codebase. PackageRegistry appears only in PluginSystem.cpp, while open_registry is declared in LuaEngine.hpp and implemented in LuaEngine.cpp, taking a const LuaRegistry& parameter.

## Facts
- PackageRegistry found in src/slic3r-shared/src/Slic3r/App/Lua/PluginSystem.cpp
- open_registry declared in src/slic3r-biz-lua/include/Slic3r/Biz/Lua/LuaEngine.hpp:23
- open_registry defined in src/slic3r-biz-lua/src/Slic3r/Biz/Lua/LuaEngine.cpp:44 as void LuaEngine::open_registry(const LuaRegistry& registry)
- Command exit code was 0

## Concepts
- Lua engine registry
- git grep code search
- C++ method declaration and definition

## Files
- `src/slic3r-shared/src/Slic3r/App/Lua/PluginSystem.cpp`
- `src/slic3r-biz-lua/include/Slic3r/Biz/Lua/LuaEngine.hpp`
- `src/slic3r-biz-lua/src/Slic3r/Biz/Lua/LuaEngine.cpp`

_Importance: 4 · Confidence: 1_
