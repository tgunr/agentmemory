---
type: file_edit
title: Fix Lua module require paths from dot notation to slash notation
description: multiboard.lua
resource: agentmemory://observation/obs_mupqzymy_60916bfd0203
tags: ["Lua require path resolution", "dot-to-slash module path translation", "PluginSystem.cpp PackageRegistry", "file_edit"]
timestamp: 2026-10-01T16:28:02.455865+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

Updated Lua require statements in multiboard.lua to use forward slashes instead of dots for module paths. The change was necessary because the host resolver appends ".lua" directly to the module name without translating dots to slashes, so "lib.geometry" would fail to find lib/geometry.lua. Added explanatory comments documenting this behavior from PluginSystem.cpp PackageRegistry.

## Facts
- Changed require("lib.geometry") to require("lib/geometry")
- Changed require("lib.macros") to require("lib/macros")
- Added comments explaining host resolver uses m_path_resolver with NO dot->slash translation
- File modified: /Users/davec/src/prusaslicer-plugins/com.davec.multiboard/multiboard.lua
- Patch succeeded; lint skipped (no linter for .lua files)

## Concepts
- Lua require path resolution
- dot-to-slash module path translation
- PluginSystem.cpp PackageRegistry

## Files
- `/Users/davec/src/prusaslicer-plugins/com.davec.multiboard/multiboard.lua`

_Importance: 5 · Confidence: 1_
