---
type: file_edit
title: Rename plugin to baseplate with part-sized defaults
description: multiboard.lua plugin info block updated from tile to baseplate variant
resource: agentmemory://observation/obs_muprrbmy_c3f233b853b1
tags: ["PrusaSlicer plugin", "Multiboard baseplate", "param defaults", "file_edit"]
timestamp: 2026-10-01T16:49:19.014396+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

The plugin's info block was reworked from a large tile generator to a baseplate generator, with defaults sized to actual Multiboard hardware parts. Also corrected a Lua syntax typo where rail_len's type used == instead of =. Lint skipped because no Lua linter is configured.

## Facts
- Changed plugin id from "tile" to "baseplate" in /Users/davec/src/prusaslicer-plugins/com.davec.multiboard/multiboard.lua
- Updated title to "Generate Multiboard baseplate" and menu to "Generators/Multiboard baseplate"
- Defaults sized to real Multiboard parts: Clip Tool 25mm, Dual Clip 7x10.3mm, Ironing Stack keychain 32.3mm; 40mm baseplate is next round size up
- tile_size default changed from 200 to 40; thickness 6.2 to 3; sides 8 to 0 (square)
- rail_len type fixed from == to = (bug fix)
- label_w/label_h default to 0; layer_marker default 0; rail_count 1; hole_inset 4

## Concepts
- PrusaSlicer plugin
- Multiboard baseplate
- param defaults

## Files
- `/Users/davec/src/prusaslicer-plugins/com.davec.multiboard/multiboard.lua`

_Importance: 5 · Confidence: 1_
