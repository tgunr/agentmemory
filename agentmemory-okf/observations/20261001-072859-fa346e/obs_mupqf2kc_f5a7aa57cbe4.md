---
type: file_edit
title: Hardened Lua chunk loader environment with stdlibs
description: diagnose_load.lua now pre-populates sandbox env with table/string/math/os/io and wraps chunk in pcall/setfenv-compatible call
resource: agentmemory://observation/obs_mupqf2kc_f5a7aa57cbe4
tags: ["Lua sandbox environment", "setfenv", "pcall", "PrusaSlicer plugins", "file_edit"]
timestamp: 2026-10-01T16:11:47.769680+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

A patch updated the Lua diagnostic loader to inject standard libraries into the chunk's environment while retaining _G fallback, and made the pcall invocation compatible with both setfenv and setfenv-less Lua runtimes. This improves sandboxed execution diagnostics for PrusaSlicer multiboard plugins.

## Facts
- Replaced `local env = {}; setmetatable(env, { __index = _G })` with `local env = setmetatable({ table = table, string = string, math = math, os = os, io = io }, { __index = _G })`
- Changed `pcall(chunk)` to `pcall(setfenv and function() return chunk() end or chunk)` for Lua version compatibility
- File modified: /Users/davec/src/prusaslicer-plugins/com.davec.multiboard/tools/diagnose_load.lua
- Lint status: skipped (no linter for .lua files)

## Concepts
- Lua sandbox environment
- setfenv
- pcall
- PrusaSlicer plugins

## Files
- `/Users/davec/src/prusaslicer-plugins/com.davec.multiboard/tools/diagnose_load.lua`

_Importance: 5 · Confidence: 1_
