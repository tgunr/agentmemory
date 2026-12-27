---
type: file_edit
title: Refactor multiboard.lua module loading for two-phase PrusaSlicer plugin scan
description: Patch applied to com.davec.multiboard/multiboard.lua
resource: agentmemory://observation/obs_mupqg9ct_c52430697d41
tags: ["PrusaSlicer plugin", "Lua lazy loading", "PackageRegistry", "layer_gcode", "multiboard.lua", "file_edit"]
timestamp: 2026-10-01T16:12:43.225111+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

A patch refactored multiboard.lua to defer module requires into lazy functions so the plugin survives PrusaSlicer's two-phase plugin loading, where scan time runs in a bare LuaEngine without require. The comments were expanded to explain the host contract: info and execute must be globals, the file loads twice, and top-level require would silently prevent menu registration. make_plate_def now receives the geometry module as a parameter instead of capturing a top-level require.

## Facts
- File patched: /Users/davec/src/prusaslicer-plugins/com.davec.multiboard/multiboard.lua
- Top-level require("lib.geometry") and require("lib.macros") replaced with lazy loaders geom() and macro_mod()
- make_plate_def signature changed from make_plate_def(params) to make_plate_def(geometry, params)
- Comments updated to document two-phase loading: scan time in bare LuaEngine (no require), run time with api module and PackageRegistry
- Patch succeeded; lint skipped (no linter for .lua files)

## Concepts
- PrusaSlicer plugin
- Lua lazy loading
- PackageRegistry
- layer_gcode
- multiboard.lua

## Files
- `/Users/davec/src/prusaslicer-plugins/com.davec.multiboard/multiboard.lua`

_Importance: 5 · Confidence: 1_
