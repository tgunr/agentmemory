---
type: discovery
title: Found emit_custom_gcode_per_print_z implementation in GCode.cpp
description: Searched PrusaSlicer GCode.cpp and viewed custom G-code per-Z handling logic
resource: agentmemory://observation/obs_mupocjka_1bc0c1cfc846
tags: ["custom G-code per print Z", "PrusaSlicer GCode generation", "ProcessLayer namespace", "CustomGCode::Type enum", "G-code placeholder parsing", "discovery"]
timestamp: 2026-10-01T15:13:50.598532+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

Explored src/libslic3r/src/libslic3r/GCode.cpp to locate and review emit_custom_gcode_per_print_z, which injects user-defined G-code at specific print Z heights. The function branches on custom G-code type, delegating color/tool changes to a separate function, handling pause messages, and processing template or raw custom G-code with reserved tags for downstream firmware post-processing.

## Facts
- Function ProcessLayer::emit_custom_gcode_per_print_z defined at line 2129 in src/libslic3r/src/libslic3r/GCode.cpp
- Two call sites at lines 2823 and 2857 in the same file
- Handles CustomGCode::Type: ColorChange, ToolChange, PausePrint, Template, and Custom
- ColorChange/ToolChange delegate to emit_custom_color_change_gcode_per_print_z
- PausePrint adds reserved tag Pause_Print, optional M117 message, and processes pause_print_gcode placeholder
- Template/custom types add reserved tag Custom_Code and process template_custom_gcode or custom_gcode.extra
- Uses Biz::libpgcode::Tags namespace for reserved tag constants
- Tool Change asserted as Color Change only for single-extruder printers (material_slot_count == 1)

## Concepts
- custom G-code per print Z
- PrusaSlicer GCode generation
- ProcessLayer namespace
- CustomGCode::Type enum
- G-code placeholder parsing

## Files
- `src/libslic3r/src/libslic3r/GCode.cpp`

_Importance: 5 · Confidence: 1_
