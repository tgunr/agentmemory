---
type: CommandRun
title: Verified interpolate_table macro definition across plugin and parser source
description: grep confirmed interpolate_table exists in macros.lua and PlaceholderParser.cpp
resource: agentmemory://observation/obs_muppipn4_6f2eac0476de
tags: ["PrusaSlicer macro functions", "interpolate_table piecewise-linear interpolation", "Spirit Qi parser grammar", "マルチボードプラグインマクロ", "commandrun"]
timestamp: 2026-10-01T15:46:38.029499+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

Searched for interpolate_table references to verify it is a real macro function. Found it documented in lib/macros.lua, used in geometry tests, and formally parsed by the C++ PlaceholderParser Spirit Qi grammar, confirming it is an implemented macro feature rather than an undocumented hack.

## Facts
- lib/macros.lua:38 documents interpolate_table() as piecewise-linear and a documented macro function
- lib/macros.lua:49-57 references interpolate_table in macro documentation and an arithmetic-only variant
- tools/test_geometry.lua:248-249 checks that generated ramps use interpolate_table or layer_z
- /tmp/PS/src/slic3r-biz-parser/src/Slic3r/Biz/Parser/PlaceholderParser.cpp:2191-2222 defines Spirit Qi grammar rules parsing the interpolate_table keyword and interpolate_table_list
- Command ran in ~/src/prusaslicer-plugins/com.davec.multiboard

## Concepts
- PrusaSlicer macro functions
- interpolate_table piecewise-linear interpolation
- Spirit Qi parser grammar
- マルチボードプラグインマクロ

## Files
- `~/src/prusaslicer-plugins/com.davec.multiboard/lib/macros.lua`
- `~/src/prusaslicer-plugins/com.davec.multiboard/tools/test_geometry.lua`
- `/tmp/PS/src/slic3r-biz-parser/src/Slic3r/Biz/Parser/PlaceholderParser.cpp`

_Importance: 5 · Confidence: 1_
