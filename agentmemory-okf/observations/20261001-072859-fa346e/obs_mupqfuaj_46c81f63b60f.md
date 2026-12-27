---
type: CommandRun
title: Viewed PluginBundle.cpp load_plugins() implementation
description: Examined lines 278-296 of PluginBundle.cpp from git HEAD
resource: agentmemory://observation/obs_mupqfuaj_46c81f63b60f
tags: ["C++ plugin loading", "Lua scripting", "sol2 library", "carga de plugins C++", "commandrun"]
timestamp: 2026-10-01T16:12:23.703357+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 4
confidence: 1
---
# Summary

The user inspected the load_plugins() method in PluginBundle.cpp, which dynamically discovers and loads Lua plugin files. The implementation shows per-plugin LuaEngine instantiation, file execution via sol2, and structured error handling for failed plugin loads. This reveals the plugin architecture used by the application.

## Facts
- Command: git show HEAD:src/slic3r-shared/src/Slic3r/App/Lua/PluginBundle.cpp | sed -n '278,296p'
- Function: PluginBundle::Plugins PluginBundle::load_plugins()
- Iterates files from m_content_provider->list_files(), filtering for .lua extensions
- Creates Biz::Lua::LuaEngine instance per plugin and runs via lua.run_file()
- Uses sol::protected_function_result and sol::error (sol2 library) for Lua execution
- Errors logged with SPDLOG_ERROR for both exceptions and invalid script results
- Working directory: /private/tmp/PS

## Concepts
- C++ plugin loading
- Lua scripting
- sol2 library
- carga de plugins C++

## Files
- `src/slic3r-shared/src/Slic3r/App/Lua/PluginBundle.cpp`

_Importance: 4 · Confidence: 1_
