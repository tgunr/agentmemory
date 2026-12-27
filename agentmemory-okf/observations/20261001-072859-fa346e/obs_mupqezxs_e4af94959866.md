---
type: CommandRun
title: Lua diagnose_load.lua fails with concat type error
description: Diagnosing PrusaSlicer plugin bundle com.davec.multiboard
resource: agentmemory://observation/obs_mupqezxs_e4af94959866
tags: ["Lua table.concat type error", "PrusaSlicer plugin diagnostics", "commandrun"]
timestamp: 2026-10-01T16:11:44.365020+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

The Lua diagnostic script for the PrusaSlicer multiboard plugin loaded the manifest successfully but crashed at line 71 while calling table.concat because a function was passed instead of a table. This prevents inspection of the 3 Lua files in the bundle.

## Facts
- manifest.id = com.davec.multiboard, manifest.version = 1.0.0
- Script scans 3 .lua files under the bundle
- Error at tools/diagnose_load.lua:71: bad argument #1 to 'concat' (table expected, got function)
- Exit code 1, command ran in /Users/davec/src/prusaslicer-plugins/com.davec.multiboard

## Concepts
- Lua table.concat type error
- PrusaSlicer plugin diagnostics

## Files
- `tools/diagnose_load.lua`

_Importance: 5 · Confidence: 1_
