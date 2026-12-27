---
type: CommandRun
title: Replaced PrusaSlicer Lua plugin with symlink to source
description: post_tool_call hook, terminal
resource: agentmemory://observation/obs_mupqjy18_f3da0376fa0c
tags: ["symlink", "PrusaSlicer Lua plugin", "plugin development workflow", "PrusaSlicer プラグイン", "commandrun"]
timestamp: 2026-10-01T16:15:35.177273+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

The agent cleaned out old PrusaSlicer plugin directories from the Lua plugins folder and replaced com.davec.multiboard with a symlink to the active source tree under /Users/davec/src/prusaslicer-plugins. A diff confirmed the symlinked multiboard.lua is identical to the source file, keeping the dev plugin in sync with PrusaSlicer's runtime plugin directory.

## Facts
- Working directory: /Users/davec/Library/Application Support/PrusaSlicer3-dev/lua
- Removed directories: com.davec.multiboard and com.davec.probe via rm -rf
- Created symlink: com.davec.multiboard -> /Users/davec/src/prusaslicer-plugins/com.davec.multiboard
- Verified symlink target multiboard.lua matches source via diff -q: IN SYNC
- Exit code: 0; recursive delete was flagged and auto-approved by smart approval
- com.davec.probe was removed but no replacement symlink was created in this command

## Concepts
- symlink
- PrusaSlicer Lua plugin
- plugin development workflow
- PrusaSlicer プラグイン

## Files
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/lua/com.davec.multiboard`
- `/Users/davec/src/prusaslicer-plugins/com.davec.multiboard/multiboard.lua`

_Importance: 5 · Confidence: 1_
