---
type: file_edit
title: Remove _G prefix from info.params access in test_plugin.lua
description: Lua parameter validation in PrusaSlicer multiboard plugin
resource: agentmemory://observation/obs_mupp8lyd_df2ae19d6a5f
tags: ["Lua global variable access (_G)", "PrusaSlicer plugin", "parameter validation", "file_edit"]
timestamp: 2026-10-01T15:38:46.691366+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 4
confidence: 1
---
# Summary

A patch removed the `_G.` global table prefix when accessing `info.params` in test_plugin.lua, simplifying the parameter validation loop that checks whether plugin parameters use valid types (float, int, bool). The edit was applied successfully with no errors.

## Facts
- Changed `for _, pd in ipairs(_G.info.params) do` to `for _, pd in ipairs(info.params) do`
- File: /Users/davec/src/prusaslicer-plugins/com.davec.multiboard/tools/test_plugin.lua
- Edit applied at line 121; patch succeeded, lint skipped (no linter for .lua)
- Context: validating that plugin param types are float|int|bool only

## Concepts
- Lua global variable access (_G)
- PrusaSlicer plugin
- parameter validation

## Files
- `/Users/davec/src/prusaslicer-plugins/com.davec.multiboard/tools/test_plugin.lua`

_Importance: 4 · Confidence: 1_
