---
type: FileRead
title: Read PrusaSlicer plugin test mock API (lines 18-67)
description: /Users/davec/src/prusaslicer-plugins/mb-tests/test_plugin.lua
resource: agentmemory://observation/obs_mupqjeus_6361e3c0e277
tags: ["Lua mock API", "PrusaSlicer plugin testing", "sandboxed require", "test framework with check/fails", "fileread"]
timestamp: 2026-10-01T16:15:10.320306+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 4
confidence: 1
---
# Summary

Read the middle section of test_plugin.lua, which defines a sandboxed PrusaSlicer API mock for testing plugins. The file exposes mesh creation functions, bed projection presets, object addition, volume type constants, and a require emulator. This is test infrastructure for validating plugin behavior without the real PrusaSlicer host.

## Facts
- File is 213 lines total, 7884 bytes; read offset 18 with limit 50 showed lines 18-67
- Mock _G.api includes make_cylinder(radius, height, fa), make_cube(dx, dy, dz), project.current_bed(), project.add_object(def)
- project.current_bed().print_presets().set(name, value) stores _G.__preset_name and _G.__preset_value
- project.add_object(def) stores _G.__added and returns { type = 1 }
- _G.VolumeType = { Solid = 1, Negative = 2, Modifier = 3 }
- sandboxed_require(name) emulates require via dofile with dot-to-slash path resolution
- Test framework uses local fails counter and check(ok, msg) function printing ok/FAIL
- Output was truncated; hint suggests continuing at offset=68

## Concepts
- Lua mock API
- PrusaSlicer plugin testing
- sandboxed require
- test framework with check/fails

## Files
- `/Users/davec/src/prusaslicer-plugins/mb-tests/test_plugin.lua`

_Importance: 4 · Confidence: 1_
