---
type: CommandRun
title: Lua test plugin fails on removed setfenv global
description: Executing tools/test_plugin.lua in PrusaSlicer multiboard plugin repo
resource: agentmemory://observation/obs_mupp8396_f6acdf507c3f
tags: ["Lua setfenv", "Lua version compatibility", "PrusaSlicer plugin testing", "commandrun"]
timestamp: 2026-10-01T15:38:22.453657+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

The multiboard plugin test script failed because it calls setfenv, a Lua 5.1 global removed in Lua 5.2 and later. This version incompatibility suggests the plugin's test tooling needs updating to run on modern Lua interpreters.

## Facts
- Command: cd ~/src/prusaslicer-plugins/com.davec.multiboard && lua tools/test_plugin.lua 2>&1 | tail -45
- Error: attempt to call a nil value (global 'setfenv') at tools/test_plugin.lua line 79
- setfenv was removed in Lua 5.2+, indicating the script targets Lua 5.1
- Process exited with code 0 despite the runtime error

## Concepts
- Lua setfenv
- Lua version compatibility
- PrusaSlicer plugin testing

## Files
- `tools/test_plugin.lua`
- `~/src/prusaslicer-plugins/com.davec.multiboard`

_Importance: 5 · Confidence: 1_
