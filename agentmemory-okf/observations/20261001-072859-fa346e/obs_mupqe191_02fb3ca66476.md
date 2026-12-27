---
type: Search
title: Found min_slicer_version references in Slic3r Lua plugin code
description: Searched C++/header files for min_slicer_version usage
resource: agentmemory://observation/obs_mupqe191_02fb3ca66476
tags: ["Lua plugin", "semver", "Slic3r", "PluginBundle", "search"]
timestamp: 2026-10-01T16:10:59.408269+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 3
confidence: 1
---
# Summary

A git grep search located two references to min_slicer_version in the Slic3r Lua plugin bundle code: a Semver-typed member declaration in PluginBundle.hpp and its retrieval via SAFE_GET macro in PluginBundle.cpp. This relates to the version requirement checking mechanism for Lua plugins in Slic3r.

## Facts
- Declaration: src/slic3r-shared/include/Slic3r/App/Lua/PluginBundle.hpp line 39 - Semver min_slicer_version;
- Usage: src/slic3r-shared/src/Slic3r/App/Lua/PluginBundle.cpp line 122 - SAFE_GET(min_slicer_version)
- Command: git grep -n 'min_slicer_version' -- '*.cpp' '*.hpp' in /tmp/PS

## Concepts
- Lua plugin
- semver
- Slic3r
- PluginBundle

## Files
- `src/slic3r-shared/include/Slic3r/App/Lua/PluginBundle.hpp`
- `src/slic3r-shared/src/Slic3r/App/Lua/PluginBundle.cpp`

_Importance: 3 · Confidence: 1_
