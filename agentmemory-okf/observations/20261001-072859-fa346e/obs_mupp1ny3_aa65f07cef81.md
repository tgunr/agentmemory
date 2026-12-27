---
type: FileRead
title: LuaEngine.cpp sandboxed Lua scripting implementation
description: src/slic3r-biz-lua/src/Slic3r/Biz/Lua/LuaEngine.cpp
resource: agentmemory://observation/obs_mupp1ny3_aa65f07cef81
tags: ["Lua scripting engine", "sol2 C++ Lua bindings", "sandboxing", "fileread"]
timestamp: 2026-10-01T15:33:22.677912+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 4
confidence: 1
---
# Summary

Read the LuaEngine.cpp implementation which exposes a sandboxed Lua engine to Slic3r. It restricts file-loading and metatable operations to prevent unsafe scripting, and supports running scripts from source or files with custom path resolution.

## Facts
- File path: src/slic3r-biz-lua/src/Slic3r/Biz/Lua/LuaEngine.cpp
- Uses sol2 library to embed Lua; opens base, table, math, string libraries
- Bans dangerous Lua keys: dofile, loadfile, load by setting them to sol::lua_nil
- Wraps setmetatable and getmetatable to throw sol::error if target is not a table
- run_script executes Lua source via m_state.script(source)
- run_file reads file with boost::nowide::ifstream, prepends @ to path for Lua error reporting, loads and runs chunk
- Supports path resolver callback via set_path_resolver / path_resolver

## Concepts
- Lua scripting engine
- sol2 C++ Lua bindings
- sandboxing

## Files
- `src/slic3r-biz-lua/src/Slic3r/Biz/Lua/LuaEngine.cpp`

_Importance: 4 · Confidence: 1_
