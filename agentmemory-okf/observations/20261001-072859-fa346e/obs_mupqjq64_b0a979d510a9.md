---
type: CommandRun
title: PrusaSlicer multiboard.lua installed copy differs from source
description: Verified lua plugin installation and manifest
resource: agentmemory://observation/obs_mupqjq64_b0a979d510a9
tags: ["PrusaSlicer Lua plugin", "manifest.json", "multiboard", "commandrun"]
timestamp: 2026-10-01T16:15:24.985226+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the PrusaSlicer3-dev lua plugin folder and compared the installed multiboard.lua against the source copy in ~/src/prusaslicer-plugins. The two files differ, meaning the installed plugin is out of sync with the source repository. The manifest.json was also displayed, confirming plugin metadata including ID, version, license, and required API version.

## Facts
- Working directory: /Users/davec/Library/Application Support/PrusaSlicer3-dev/lua
- Installed plugin dirs present: com.davec.multiboard and com.davec.probe
- diff -q shows installed multiboard.lua and ~/src/prusaslicer-plugins/com.davec.multiboard/multiboard.lua differ
- manifest.json: id=com.davec.multiboard, name=Multiboard, version=1.0.0, min_slicer_version=3.0.0, author=davec, license=MIT, category=Generators
- required_apis: project.plugin 1.0.0

## Concepts
- PrusaSlicer Lua plugin
- manifest.json
- multiboard

## Files
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/lua/com.davec.multiboard/multiboard.lua`
- `/Users/davec/src/prusaslicer-plugins/com.davec.multiboard/multiboard.lua`
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/lua/com.davec.multiboard/manifest.json`

_Importance: 5 · Confidence: 1_
