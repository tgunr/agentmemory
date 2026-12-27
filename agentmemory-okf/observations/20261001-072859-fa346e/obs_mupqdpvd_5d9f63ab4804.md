---
type: discovery
title: PrusaSlicer Lua plugin directory structure
description: Listed /Users/davec/Library/Application Support/PrusaSlicer3-dev/lua
resource: agentmemory://observation/obs_mupqdpvd_5d9f63ab4804
tags: ["PrusaSlicer Lua plugins", "plugin directory structure", "manifest.json", "discovery"]
timestamp: 2026-10-01T16:10:44.661209+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 3
confidence: 1
---
# Summary

Explored the PrusaSlicer3-dev Lua plugin directory to understand the existing plugin layout. Two custom plugins (multiboard and probe) are installed, each following a structure with manifest.json, main entry script, lib modules, and optional templates/tools folders. This establishes the conventions for adding or modifying PrusaSlicer Lua plugins.

## Facts
- Lua plugin directory located at /Users/davec/Library/Application Support/PrusaSlicer3-dev/lua
- Two plugins present: com.davec.multiboard and com.davec.probe
- Each plugin contains manifest.json, a main .lua entry point, and a lib/ folder with supporting modules
- com.davec.multiboard includes lib/geometry.lua, lib/macros.lua, templates/, tools/ with test_geometry.lua, test_plugin.lua, test_rotation.lua
- com.davec.probe includes lib/jsonish.lua, lib/probe_mod.lua

## Concepts
- PrusaSlicer Lua plugins
- plugin directory structure
- manifest.json

## Files
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/lua`
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/lua/com.davec.multiboard`
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/lua/com.davec.probe`

_Importance: 3 · Confidence: 1_
