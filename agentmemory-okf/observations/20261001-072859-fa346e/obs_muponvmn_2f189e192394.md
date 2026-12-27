---
type: CommandRun
title: Lua geometry test fails on table arithmetic
description: Ran test_geometry.lua after sed replaced math.hypot calls
resource: agentmemory://observation/obs_muponvmn_2f189e192394
tags: ["Lua scripting", "sed text replacement", "geometry testing", "PrusaSlicer plugins", "commandrun"]
timestamp: 2026-10-01T15:22:39.452984+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 4
confidence: 1
---
# Summary

Ran a sed replacement to change math.hypot( to hypot( in tools/test_geometry.lua, then executed the Lua test script. Two ngon_points tests passed successfully, but the script errored at line 47 when attempting arithmetic on a table value (local 'minr'). The exit code was 0 because the pipeline's final command (tail) succeeded despite the Lua error.

## Facts
- Working directory: ~/src/prusaslicer-plugins/com.davec.multiboard
- sed replaced math.hypot( with hypot( in tools/test_geometry.lua
- ngon_points tests passed: octagon returns 8 points, all vertices on circumcircle
- Runtime error at tools/test_geometry.lua:47: attempt to perform arithmetic on a table value (local 'minr')
- Exit code was 0 because output was piped through tail

## Concepts
- Lua scripting
- sed text replacement
- geometry testing
- PrusaSlicer plugins

## Files
- `tools/test_geometry.lua`

_Importance: 4 · Confidence: 1_
