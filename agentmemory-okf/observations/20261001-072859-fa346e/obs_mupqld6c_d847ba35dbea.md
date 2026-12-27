---
type: CommandRun
title: Lazy module loader pattern in multiboard.lua
description: PrusaSlicer Lua plugin module initialization
resource: agentmemory://observation/obs_mupqld6c_d847ba35dbea
tags: ["lazy loading", "Lua require", "PrusaSlicer plugin", "module pattern", "commandrun"]
timestamp: 2026-10-01T16:16:41.456334+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

A terminal command extracted the lazy module loader section from multiboard.lua, revealing that the `modules` table starts as nil and is populated on first access via require() calls for lib.geometry and lib.macros. This pattern defers module loading until runtime, which is necessary because require is not available during the plugin's scan/load phase in PrusaSlicer.

## Facts
- File: /Users/davec/Library/Application Support/PrusaSlicer3-dev/lua/com.davec.multiboard/multiboard.lua
- Lazy module loaders: `modules` is nil at scan time and populated on first use at run time
- The `geom()` function lazily requires `lib.geometry` and `lib.macros` into the `modules` table
- `require` is absent at scan time, available at run time in the PrusaSlicer Lua environment

## Concepts
- lazy loading
- Lua require
- PrusaSlicer plugin
- module pattern

## Files
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/lua/com.davec.multiboard/multiboard.lua`

_Importance: 5 · Confidence: 1_
