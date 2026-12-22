---
type: CommandRun
title: Inspect GCode.cpp layer gcode insertion logic
description: Examined GCode.cpp lines 2715-2730 and 2765-2780, checked whether layer_gcode is a PrintConfig profile option, and added resources-src to git sparse-checkout
resource: agentmemory://observation/obs_mupodton_92e152ca1f94
tags: ["GCode layer change", "before_layer_gcode", "layer_gcode", "placeholder_parser_process", "print config profile", "libslic3r GCode.cpp", "git sparse-checkout", "commandrun"]
timestamp: 2026-10-01T15:14:50.371435+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

The command inspected how per-layer G-code snippets are injected during layer changes, distinguishing before_layer_gcode from layer_gcode in GCode.cpp. The grep showed no layer_gcode definition in PrintConfig.cpp, which is relevant for determining whether layer_gcode is a valid print-profile setting. Adding resources-src to sparse-checkout was done to make resource files available for subsequent builds or inspection.

## Facts
- In GCode.cpp set_new_layer logic, before_layer_gcode is emitted when !first_layer and the config string before_layer_gcode is non-empty; placeholders layer_num, layer_z, max_layer_z are set and processed via placeholder_parser_process with the writer's extruder id
- A second block emits layer_gcode when !first_layer and layer_gcode is non-empty; it uses m_layer_index (not m_layer_index + 1) for layer_num, alongside layer_z and max_layer_z
- grep for layer_gcode in PrintConfig.cpp produced no matching lines, suggesting layer_gcode is not defined as a print-profile option in that file (or is defined elsewhere)
- Command ran with exit code 0; git sparse-checkout add resources-src completed (only tail line shown)
- Working directory was /tmp/PS, indicating a local checkout of a Slic3r-based slicer source tree (libslic3r)

## Concepts
- GCode layer change
- before_layer_gcode
- layer_gcode
- placeholder_parser_process
- print config profile
- libslic3r GCode.cpp
- git sparse-checkout

## Files
- `src/libslic3r/src/libslic3r/GCode.cpp`
- `src/libslic3r/src/libslic3r/PrintConfig.cpp`

_Importance: 5 · Confidence: 1_
