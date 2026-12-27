---
type: CommandRun
title: Inspected PackageRegistry in PluginSystem.cpp via git show
description: Searched HEAD version of Slic3r Lua plugin system source
resource: agentmemory://observation/obs_mupqu614_ef50cef6452a
tags: ["Lua plugin system", "secure require", "C++ Lua integration", "PackageRegistry", "commandrun"]
timestamp: 2026-10-01T16:23:32.099525+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

Extracted the PackageRegistry class implementation from the git HEAD version of PluginSystem.cpp to understand how the Slic3r Lua plugin system securely loads modules. The registry uses a cached, C++-mediated require that reads files from disk and compiles them through sol2, preventing regular Lua scripts from accessing the registry directly.

## Facts
- Command: git show HEAD:src/slic3r-shared/src/Slic3r/App/Lua/PluginSystem.cpp | grep -n -B10 -A55 'PackageRegistry' | head -90
- PackageRegistry is a class in namespace Slic3r::App::Lua with register_api(Biz::Lua::LuaEngine&) method
- register_api overrides Lua's global 'require' with safe_require, which checks a secure cache (_SECURE_REQUIRE_CACHE) in the Lua registry before loading modules
- Module resolution delegates to lua.resolve_file via m_path_resolver; missing modules raise luaL_error with 'System Error: Module not found'
- Lua files are read purely in C++ using boost::nowide::ifstream, then compiled with sol::load_result and executed via loaded_chunk()
- PackageRegistry is instantiated and registered in PluginSystem::finalize_run() at line 177-178 via lua.open_registry
- Exit code was 0 with no error

## Concepts
- Lua plugin system
- secure require
- C++ Lua integration
- PackageRegistry

## Files
- `src/slic3r-shared/src/Slic3r/App/Lua/PluginSystem.cpp`

_Importance: 5 · Confidence: 1_
