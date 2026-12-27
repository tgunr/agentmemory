---
type: Error
title: Terminal call failed due to wrong parameter name
description: Attempted shell greps on a G-code file; terminal rejected the 'code' parameter
resource: agentmemory://observation/obs_mupr18lg_d9702e98c046
tags: ["G-code tool numbering (T[0-9] lines)", "G-code configuration comments (nozzle_diameter, filament_settings_id, filament_type)", "terminal tool parameter naming", "error"]
timestamp: 2026-10-01T16:29:02.019539+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 2
confidence: 1
---
# Summary

The agent tried to inspect G-code tool numbering and filament/extruder configuration with several grep commands, but the terminal tool rejected the call because the parameter was passed as 'code' instead of 'command'. No data was gathered, so the next step is to re-run the same greps with the correct parameter name.

## Facts
- terminal tool requires the parameter name 'command', not 'code'; use execute_code(code=...) for Python or retry as terminal(command=...)
- Target file: /Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode
- Intended checks: lines matching ^T[0-9] for tool numbering, plus '; nozzle_diameter', '; filament_settings_id', '; filament_type' config lines
- No output was produced; the command did not execute

## Concepts
- G-code tool numbering (T[0-9] lines)
- G-code configuration comments (nozzle_diameter, filament_settings_id, filament_type)
- terminal tool parameter naming

## Files
- `/Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode`

_Importance: 2 · Confidence: 1_
