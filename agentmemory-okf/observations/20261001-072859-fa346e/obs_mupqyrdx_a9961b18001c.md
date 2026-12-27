---
type: CommandRun
title: PrusaSlicer dev Lua plugins fail to load: Missing info table
description: grep of shared_runtime/log.txt for plugin|lua|multiboard
resource: agentmemory://observation/obs_mupqyrdx_a9961b18001c
tags: ["Lua plugin loading", "PrusaSlicer plugin architecture", "PluginBundle metadata parsing", "commandrun"]
timestamp: 2026-10-01T16:27:06.403011+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the PrusaSlicer dev shared runtime log and grepped for plugin/lua/multiboard lines. The output shows repeated "Missing info table" failures from PluginBundle.cpp when parsing metadata for dev Lua plugins under /Users/davec/Library/Application Support/PrusaSlicer3-dev/lua/, including com.davec.multiboard and com.davec.probe. The log notes these may be non-errors for shared modules, but several explicit "Failed loading plugin" errors indicate real plugin load failures.

## Facts
- Log file: /Users/davec/Library/Application Support/PrusaSlicer3-dev/shared_runtime/log.txt, 496968 bytes
- PluginBundle.cpp:308 reports "Parsing metadata ... unsuccessful: Missing info table" for multiple Lua files
- PluginBundle.cpp:296 reports "Failed loading plugin" for multiboard.lua, probe.lua, test_rotation.lua, test_geometry.lua, test_plugin.lua
- Affected dev plugins: com.davec.multiboard (multiboard.lua, lib/macros.lua, lib/geometry.lua, tools/*.lua) and com.davec.probe (probe.lua, lib/probe_mod.lua, lib/jsonish.lua)
- Log hints "This may not be an error if the .lua file is not a plugin but shared module"
- Errors occurred 2026-10-01 between 11:06 and 11:09

## Concepts
- Lua plugin loading
- PrusaSlicer plugin architecture
- PluginBundle metadata parsing

## Files
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/shared_runtime/log.txt`
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/lua/com.davec.multiboard/multiboard.lua`
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/lua/com.davec.probe/probe.lua`

_Importance: 5 · Confidence: 1_
