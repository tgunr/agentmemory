---
type: CommandRun
title: PrusaSlicer lua dir and multiboard plugin bundle listed
description: Terminal ls confirmed symlink and plugin source contents
resource: agentmemory://observation/obs_muppicvg_03514263a1f1
tags: ["PrusaSlicer Lua plugin", "symlink", "commandrun"]
timestamp: 2026-10-01T15:46:21.479605+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 3
confidence: 1
---
# Summary

The terminal listed the PrusaSlicer dev lua directory, revealing a symlink named com.davec.probe pointing to the probe plugin source. It also confirmed the multiboard plugin bundle is present at ~/src/prusaslicer-plugins/com.davec.multiboard/ with manifest, main script, lib, templates, and tools directories.

## Facts
- /Users/davec/Library/Application Support/PrusaSlicer3-dev/lua/ contains symlink com.davec.probe -> /Users/davec/src/prusaslicer-plugins/com.davec.probe
- ~/src/prusaslicer-plugins/com.davec.multiboard/ exists with manifest.json, multiboard.lua, lib/, templates/, tools/
- multiboard.lua is 7922 bytes

## Concepts
- PrusaSlicer Lua plugin
- symlink

## Files
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/lua/com.davec.probe`
- `/Users/davec/src/prusaslicer-plugins/com.davec.multiboard/manifest.json`
- `/Users/davec/src/prusaslicer-plugins/com.davec.multiboard/multiboard.lua`

_Importance: 3 · Confidence: 1_
