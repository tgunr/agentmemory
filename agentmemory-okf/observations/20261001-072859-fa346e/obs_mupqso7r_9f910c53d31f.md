---
type: CommandRun
title: Viewed Plugin.cpp execute method from Slic3r Lua plugin system
description: git show HEAD:src/slic3r-shared/src/Slic3r/App/Lua/Plugin.cpp lines 148-210
resource: agentmemory://observation/obs_mupqso7r_9f910c53d31f
tags: ["C++ Lua plugin integration", "sol3 Lua binding", "Slic3r plugin system", "commandrun"]
timestamp: 2026-10-01T16:22:22.356604+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 4
confidence: 1
---
# Summary

Retrieved the Plugin class implementation from Slic3r's Lua plugin subsystem via git show. The execute method shows how Lua scripts are loaded with a path resolver, invoked with parameters, and how errors are wrapped and logged before triggering a render request through platform services.

## Facts
- Plugin constructor takes std::string path and PluginMeta meta, stores both via std::move
- execute() configures a SafeFileResolver on Biz::Lua::LuaEngine, then runs the plugin's Lua file
- LuaException is rethrown; std::exception is wrapped into Biz::Lua::LuaException with the plugin path
- Invokes the global Lua function "execute" with params passed as a sol::table
- Execution errors are logged via SPDLOG_ERROR with the script path and error message
- After running, the path resolver is cleared and Biz::Platform::PlatformServices requests a render
- Source file: src/slic3r-shared/src/Slic3r/App/Lua/Plugin.cpp

## Concepts
- C++ Lua plugin integration
- sol3 Lua binding
- Slic3r plugin system

## Files
- `src/slic3r-shared/src/Slic3r/App/Lua/Plugin.cpp`

_Importance: 4 · Confidence: 1_
