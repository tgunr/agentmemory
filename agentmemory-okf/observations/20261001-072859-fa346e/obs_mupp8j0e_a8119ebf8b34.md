---
type: file_edit
title: Updated test_plugin.lua to read globals from env instead of _G
description: Patched /Users/davec/src/prusaslicer-plugins/com.davec.multiboard/tools/test_plugin.lua
resource: agentmemory://observation/obs_mupp8j0e_a8119ebf8b34
tags: ["Lua custom environment", "_G vs env global access", "Lua test assertions", "file_edit"]
timestamp: 2026-10-01T15:38:42.873811+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

A patch modified test_plugin.lua to access info and execute globals through the custom environment table (env) rather than _G, since multiboard.lua places these globals in env due to the custom environment setup. The surrounding param validation loop was also updated to use the local info reference. This ensures the test correctly inspects where the plugin globals actually live.

## Facts
- Replaced _G.info/_G.execute references with env.info/env.execute local variables
- Updated loop to iterate info.params instead of _G.info.params
- Reason: multiboard.lua assigns info/execute as globals in the custom environment (env), not the real _G
- Lint was skipped because no linter exists for .lua files
- Patch applied successfully

## Concepts
- Lua custom environment
- _G vs env global access
- Lua test assertions

## Files
- `/Users/davec/src/prusaslicer-plugins/com.davec.multiboard/tools/test_plugin.lua`

_Importance: 5 · Confidence: 1_
