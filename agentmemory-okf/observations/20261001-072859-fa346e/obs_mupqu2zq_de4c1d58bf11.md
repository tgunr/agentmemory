---
type: FileRead
title: LuaEngine.cpp source retrieved from git HEAD
description: Read first 120 lines of Slic3r Biz Lua engine implementation
resource: agentmemory://observation/obs_mupqu2zq_de4c1d58bf11
tags: ["sol2", "Lua sandboxing", "C++ Lua integration", "metatable restriction", "fileread"]
timestamp: 2026-10-01T16:23:28.161265+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

Retrieved the LuaEngine.cpp source from git HEAD to inspect how the Slic3r Biz Lua sandbox is implemented. The engine restricts dangerous Lua functions (dofile, loadfile, load) and validates metatable targets, showing a security-focused embedding pattern using sol2. This matters because it defines the trusted boundary for Lua scripting in the project.

## Facts
- File path: src/slic3r-biz-lua/src/Slic3r/Biz/Lua/LuaEngine.cpp (from git HEAD via git show)
- Namespace: Slic3r::Biz::Lua
- Uses sol2 library (sol::state, sol::lib::base, sol::lib::table, sol::lib::math, sol::lib::string)
- Bans Lua keys dofile, loadfile, load by setting them to sol::lua_nil
- Wraps setmetatable and getmetatable to throw sol::error if target is not a table
- Provides run_script, run_file, resolve_file, set_path_resolver, path_resolver, open_registry methods
- run_file reads via boost::nowide::ifstream and loads chunk with @ prefixed path for error reporting
- Uses fmt::format for exception messages and LuaException for errors

## Concepts
- sol2
- Lua sandboxing
- C++ Lua integration
- metatable restriction

## Files
- `src/slic3r-biz-lua/src/Slic3r/Biz/Lua/LuaEngine.cpp`

_Importance: 5 · Confidence: 1_
