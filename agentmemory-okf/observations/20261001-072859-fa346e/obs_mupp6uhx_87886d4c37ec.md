---
type: CommandRun
title: Lua test_rotation.lua fails: math.atan2 is nil
description: Ran in ~/src/prusaslicer-plugins/com.davec.multiboard
resource: agentmemory://observation/obs_mupp6uhx_87886d4c37ec
tags: ["Lua math library compatibility", "math.atan2 vs math.atan", "commandrun"]
timestamp: 2026-10-01T15:37:24.448937+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 4
confidence: 1
---
# Summary

The test script tools/test_rotation.lua was executed with Lua and crashed because it calls math.atan2, which is nil in the installed Lua version (likely 5.3+ where atan2 was replaced by two-argument math.atan). The failure occurs in the 'angles' function at line 11, preventing the rotation test from running.

## Facts
- Command: cd ~/src/prusaslicer-plugins/com.davec.multiboard && lua tools/test_rotation.lua 2&>1
- Error: attempt to call a nil value (field 'atan2') at tools/test_rotation.lua:11 in local 'angles'
- Stack trace: line 11 in local 'angles', line 33 in main chunk
- Exit code: 1 (script failed)
- Likely cause: math.atan2 removed/deprecated in Lua 5.3+; use math.atan(y, x) instead

## Concepts
- Lua math library compatibility
- math.atan2 vs math.atan

## Files
- `~/src/prusaslicer-plugins/com.davec.multiboard/tools/test_rotation.lua`

_Importance: 4 · Confidence: 1_
