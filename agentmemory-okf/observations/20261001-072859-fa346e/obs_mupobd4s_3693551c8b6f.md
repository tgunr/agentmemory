---
type: CommandRun
title: Downloaded and grepped PrusaSlicer CustomGCode.hpp
description: Fetched libslic3r CustomGCode header to /tmp/cgh.hpp and searched for custom G-code symbols
resource: agentmemory://observation/obs_mupobd4s_3693551c8b6f
tags: ["PrusaSlicer", "libslic3r", "Custom G-code", "CustomGCode.hpp", "tool changes", "color changes", "print Z custom gcode", "commandrun"]
timestamp: 2026-10-01T15:12:55.610507+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 4
confidence: 1
---
# Summary

The agent fetched PrusaSlicer's custom G-code header and inspected its public API to understand how custom G-code and tool/color changes are modeled. The results reveal helper functions for computing custom tool and color changes per print Z, but the searched command identifiers were not found in the truncated output. This matters for investigating PrusaSlicer's custom G-code implementation and pause/layer/tower behavior.

## Facts
- Command downloaded https://raw.githubusercontent.com/prusa3d/PrusaSlicer/master/src/libslic3r/include/libslic3r/CustomGCode.hpp to /tmp/cgh.hpp using curl -sL.
- Header uses include guard slic3r_CustomGCode_hpp_ and includes Slic3r/Domain/CustomGCode.hpp.
- File declares namespace CustomGCodeUtils with function check_mode_for_custom_gcode_per_print_z(Domain::CustomGCode::Info& info).
- Also declares custom_tool_changes(const Domain::CustomGCode::Info&, size_t num_extruders) and custom_color_changes(const Domain::CustomGCode::Info&, size_t num_extruders), both returning std::vector of std::pair values.
- Grep pattern included enum class, Custom, Fan_command, Pause, Change_layer, Height_tower, Temp_tower, and Print_settings; output showed only 8 lines, with no enum class or those command-specific identifiers visible in the matched excerpt.

## Concepts
- PrusaSlicer
- libslic3r
- Custom G-code
- CustomGCode.hpp
- tool changes
- color changes
- print Z custom gcode

## Files
- `/tmp/cgh.hpp`
- `src/libslic3r/include/libslic3r/CustomGCode.hpp`

_Importance: 4 · Confidence: 1_
