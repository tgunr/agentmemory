---
type: CommandRun
title: Locate Slic3r Lua plugin sources and registry loader
description: Exploratory search in /tmp/PS for Lua plugin C++ files and PluginRegistry scan/load logic
resource: agentmemory://observation/obs_mupoy1h5_1562cba9c703
tags: ["Lua plugin system", "PluginRegistry scan and load_plugins", "Slic3r plugin bundle", "C++ source layout", "commandrun"]
timestamp: 2026-10-01T15:30:33.591537+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 2
confidence: 1
---
# Summary

The agent searched the Slic3r tree to map where Lua plugin code lives and how plugins get loaded. It confirmed the plugin registry has a scan(path) entry point that loads plugins via a bundle's load_plugins(). This establishes the plugin loading path for further investigation.

## Facts
- Search ran in /tmp/PS with find over src for *Lua* *.cpp files.
- Key sources found under src/slic3r-shared/src/Slic3r/App/Lua/: PluginRegistry.cpp, PluginSystem.cpp, Plugin.cpp, PluginBundle.cpp, PluginDialog.cpp, PluginCliOps.cpp, PluginCliOpsLicenses.cpp, AuthorRegistry.cpp, ProjectApi.cpp.
- PluginRegistry::scan(const std::string& path) is defined at PluginRegistry.cpp line 29.
- Line 69 of PluginRegistry.cpp calls bundle.load_plugins() to load plugins from a bundle.
- Preset/HwConfig evaluator test files also matched the Lua path search under test/Slic3r/Biz/Preset/.

## Concepts
- Lua plugin system
- PluginRegistry scan and load_plugins
- Slic3r plugin bundle
- C++ source layout

## Files
- `src/slic3r-shared/src/Slic3r/App/Lua/PluginRegistry.cpp`
- `src/slic3r-shared/src/Slic3r/App/Lua/PluginSystem.cpp`
- `src/slic3r-shared/src/Slic3r/App/Lua/PluginBundle.cpp`
- `src/slic3r-shared/src/Slic3r/App/Lua/Plugin.cpp`
- `src/slic3r-shared/src/Slic3r/App/Lua/PluginCliOps.cpp`

_Importance: 2 · Confidence: 1_
