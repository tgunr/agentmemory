---
type: CommandRun
title: Inspected TickCodeManager methods and placeholder_parser_process usage in GCode.cpp
description: Terminal command in /tmp/PS viewing PrusaSlicer source
resource: agentmemory://observation/obs_mupod3eg_b059bf651769
tags: ["TickCodeManager", "CustomGCode", "placeholder_parser_process", "PrusaSlicer issue #10941", "commandrun"]
timestamp: 2026-10-01T15:14:16.308579+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

A terminal command displayed TickCodeManager.cpp lines 60-100 showing methods for adding pause, color change, custom G-code, and template ticks, plus the start of edit_tick. It then grepped GCode.cpp for placeholder_parser_process, revealing it is defined at line 1737 and used extensively across G-code generation hooks. The edit_tick comment documents a crash-prevention pattern tied to PrusaSlicer issue #10941 where background processes can invalidate tick iterators during dialogs.

## Facts
- TickCodeManager::add_pause_print_tick inserts TickCode with CustomGCode::Type::PausePrint
- TickCodeManager::add_color_change_tick validates color via Biz::libpgcode::is_valid_color
- TickCodeManager::add_custom_gcode_tick asserts no reserved tags via contains_reserved_tags with Biz::libpgcode::RESERVED_TAGS
- TickCodeManager::edit_tick saves previous tick value before Dialog calls to avoid iterator invalidation/crash from background processes (PrusaSlicer issue #10941)
- placeholder_parser_process is defined at GCode.cpp:1737 and invoked at 16+ locations including start_gcode, end_gcode, pause_print_gcode, color_change_gcode, layer_gcode, toolchange_gcode, between_objects_gcode, and filament gcode
- Source paths inspected: /tmp/PS/src/slic3r-shared/src/Slic3r/App/Preview/TickCodeManager.cpp and /tmp/PS/src/libslic3r/src/libslic3r/GCode.cpp

## Concepts
- TickCodeManager
- CustomGCode
- placeholder_parser_process
- PrusaSlicer issue #10941

## Files
- `/tmp/PS/src/slic3r-shared/src/Slic3r/App/Preview/TickCodeManager.cpp`
- `/tmp/PS/src/libslic3r/src/libslic3r/GCode.cpp`

_Importance: 5 · Confidence: 1_
