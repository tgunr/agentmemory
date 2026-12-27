---
type: FileRead
title: Read multiboard_gapfill.py G-code post-processor
description: Lines 30-99 of /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py (702 total lines)
resource: agentmemory://observation/obs_mups66d7_e42c85db636d
tags: ["G-code post-processing", "3D printing multiboard gap fill", "PrusaSlicer post-processing script", "Cura post-processing plugin", "Python stdlib CLI tool", "fileread"]
timestamp: 2026-10-01T17:00:52.022818+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 4
confidence: 1
---
# Summary

Read the header and beginning of multiboard_gapfill.py, a G-code post-processing script for 3D printing multiboard gap filling. The script rebases extruder moves with G92, supports Prusa and Cura layer formats, and exposes both CLI and library interfaces. This establishes the core implementation being inspected.

## Facts
- File path: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
- Total lines: 702, file size: 28438 bytes, content truncated at offset 30
- Python 3.6+ stdlib only, usable standalone or as library via from multiboard_gapfill import process_text
- CLI args: --tool, --stride, --z-gap, --temp, --fan, --from-layer, --out, --analyze, --toolchange {T,M600,custom}, --custom-change, --dry-run
- Supports PrusaSlicer post-processing script and Cura post-processing plugin integration
- Toolchange modes: T (Prusa XL default), M600 (filament change prompt), or custom gcode with {tool} placeholder
- Layer anchoring via ;LAYER_CHANGE (Prusa) or ;LAYER:n (Cura); regexes: MOVE_RE, ZPARAM_RE, EPARAM_RE, Z_COMMENT, BARE_Z_COMMENT, TOOL_RE
- FillError exception class for user-visible configuration/input errors

## Concepts
- G-code post-processing
- 3D printing multiboard gap fill
- PrusaSlicer post-processing script
- Cura post-processing plugin
- Python stdlib CLI tool

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 4 · Confidence: 1_
