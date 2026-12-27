---
type: CommandRun
title: Listed PrusaSlicer Lua App source files via GitHub API
description: Fetched directory contents from prusa3d/PrusaSlicer repository
resource: agentmemory://observation/obs_mupih814_a1b61327bf53
tags: ["GitHub API", "PrusaSlicer Lua plugin system", "C++ source file inventory", "commandrun"]
timestamp: 2026-10-01T12:29:31.236577+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 3
confidence: 1
---
# Summary

The agent used curl to query the GitHub API and list files in the PrusaSlicer Lua App directory, revealing the C++ implementation files behind the Lua plugin system and project API. This maps the surface area of PrusaSlicer's Lua scripting integration.

## Facts
- Queried GitHub API for contents of src/slic3r-shared/src/Slic3r/App/Lua in prusa3d/PrusaSlicer
- Discovered 10 files: AuthorRegistry.cpp, Plugin.cpp, PluginBundle.cpp, PluginCliOps.cpp, PluginCliOpsLicenses.cpp, PluginCliOpsLicenses.hpp, PluginDialog.cpp, PluginRegistry.cpp, PluginSystem.cpp, ProjectApi.cpp
- Command executed successfully with exit code 0

## Concepts
- GitHub API
- PrusaSlicer Lua plugin system
- C++ source file inventory

## Files
- `https://api.github.com/repos/prusa3d/PrusaSlicer/contents/src/slic3r-shared/src/Slic3r/App/Lua`

_Importance: 3 · Confidence: 1_
