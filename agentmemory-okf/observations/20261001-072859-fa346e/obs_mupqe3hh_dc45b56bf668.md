---
type: CommandRun
title: Searched Lua plugin version requirement checks
description: cd /tmp/PS; git grep for min_slicer_version/required_apis in App/Lua; PluginSystem.cpp version grep empty
resource: agentmemory://observation/obs_mupqe3hh_dc45b56bf668
tags: ["Lua plugin system", "min_slicer_version", "required_apis", "PluginBundle.cpp", "commandrun"]
timestamp: 2026-10-01T16:11:02.305644+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

Ran a git grep in the PrusaSlicer Lua app code to find where min_slicer_version and required_apis are read from plugin metadata. Found both fields are consumed in PluginBundle.cpp (lines 88, 122, 131). A follow-up grep of PluginSystem.cpp for version-related terms returned no matches, indicating version enforcement logic lives in PluginBundle rather than PluginSystem.

## Facts
- Working directory: /tmp/PS
- PluginBundle.cpp:88 uses get("required_apis", raw_data, true)
- PluginBundle.cpp:122 uses SAFE_GET(min_slicer_version)
- PluginBundle.cpp:131 assigns meta.required_apis = req_apis.value()
- PluginSystem.cpp contains no matches for slicer_version, Semver, api_version, or version

## Concepts
- Lua plugin system
- min_slicer_version
- required_apis
- PluginBundle.cpp

## Files
- `src/slic3r-shared/src/Slic3r/App/Lua/PluginBundle.cpp`
- `src/slic3r-shared/src/Slic3r/App/Lua/PluginSystem.cpp`

_Importance: 5 · Confidence: 1_
