---
type: CommandRun
title: Lua require resolves modules relative to cwd, not script location
description: Tested Lua module resolution from /tmp/reqtest and from /
resource: agentmemory://observation/obs_mupp3xq4_886d6b54556a
tags: ["Lua require", "module path resolution", "current working directory", "Lua package.path", "commandrun"]
timestamp: 2026-10-01T15:35:08.664651+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 3
confidence: 1
---
# Summary

The command demonstrated that Lua's require() resolves relative module paths against the current working directory rather than the directory of the executing script. When main.lua was run from its own directory, require("lib.m") located lib/m.lua successfully. When the same script was invoked from / using an absolute path, the require failed because ./lib/m.lua did not exist relative to /, showing that module loading is cwd-dependent in Lua.

## Facts
- Created /tmp/reqtest/lib/m.lua returning {v=1} and /tmp/reqtest/main.lua requiring "lib.m"
- Running lua main.lua from /tmp/reqtest succeeded: require ok: true 1
- Running lua /tmp/reqtest/main.lua from / failed: module 'lib.m' not found
- Lua searched ./lib/m.lua relative to cwd (/), not relative to the script's directory
- Lua version is 5.5; search paths included /opt/homebrew/share/lua/5.5/ and ./

## Concepts
- Lua require
- module path resolution
- current working directory
- Lua package.path

## Files
- `/tmp/reqtest/lib/m.lua`
- `/tmp/reqtest/main.lua`

_Importance: 3 · Confidence: 1_
