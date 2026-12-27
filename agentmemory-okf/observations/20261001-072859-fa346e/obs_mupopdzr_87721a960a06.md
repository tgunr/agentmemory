---
type: file_edit
title: Rewrite fan ramp macro conditional template
description: Updated macros.lua fan speed ramp generation in the multiboard plugin
resource: agentmemory://observation/obs_mupopdzr_87721a960a06
tags: ["Lua macros", "PrusaSlicer plugin", "fan speed ramp", "M106 fan control", "G-code conditional template", "file_edit"]
timestamp: 2026-10-01T15:23:49.909049+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 6
confidence: 1
---
# Summary

The patch changed the generated fan ramp macro from a compact conditional format to an explicit threshold-based conditional template. It clarifies fan-off behavior below z_solid and sets intermediate and full fan speeds at the configured z heights.

## Facts
- Edited /Users/davec/src/prusaslicer-plugins/com.davec.multiboard/lib/macros.lua.
- Replaced the compact M106 template with a conditional ramp template using z_full, mid, and z_solid thresholds.
- New template emits M106 S255 when layer_z >= z_full, M106 S100 when layer_z >= mid, M106 S100 when layer_z > z_solid, otherwise M106 S0.
- Added comments describing below-z_solid fan off, ramp to mid, and ramp to full behavior.
- Linting was skipped because no Lua linter is configured.

## Concepts
- Lua macros
- PrusaSlicer plugin
- fan speed ramp
- M106 fan control
- G-code conditional template

## Files
- `/Users/davec/src/prusaslicer-plugins/com.davec.multiboard/lib/macros.lua`

_Importance: 6 · Confidence: 1_
