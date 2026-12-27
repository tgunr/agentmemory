---
type: CommandRun
title: Plugin loader diagnostic confirms multiboard tile registers on installed copy
description: Ran diagnose_load.lua against the PrusaSlicer dev bundle at com.davec.multiboard
resource: agentmemory://observation/obs_mupqkk3f_32bf847925ce
tags: ["PrusaSlicer Lua plugin loader", "multiboard tile plugin registration", "diagnose_load.lua", "commandrun"]
timestamp: 2026-10-01T16:16:03.768232+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

A diagnostic Lua script was run against the installed PrusaSlicer dev plugin bundle to simulate the loader. The templates folder is empty, and the bundle contains 3 Lua files. Only multiboard.lua passes the info check and would register as com.davec.multiboard.tile under Generators / Multiboard tile, confirming the installed copy loads correctly.

## Facts
- Templates directory /Users/davec/Library/Application Support/PrusaSlicer3-dev/lua/com.davec.multiboard/templates is empty
- Manifest ID: com.davec.multiboard, version 1.0.0
- 3 .lua files scanned: geometry.lua skipped, macros.lua skipped, multiboard.lua OK
- multiboard.lua registers full id com.davec.multiboard.tile under menu "Generators / Multiboard tile"
- RESULT: 1 plugin(s) would register - com.davec.multiboard.tile [Generators / Multiboard tile]
- Exit code 0, no errors

## Concepts
- PrusaSlicer Lua plugin loader
- multiboard tile plugin registration
- diagnose_load.lua

## Files
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/lua/com.davec.multiboard`
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/lua/com.davec.multiboard/templates`
- `~/src/prusaslicer-plugins/mb-tests/diagnose_load.lua`

_Importance: 5 · Confidence: 1_
