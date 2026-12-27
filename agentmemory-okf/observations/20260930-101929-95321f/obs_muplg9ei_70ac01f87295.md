---
type: file_edit
title: Refactored Z-shift block replacement dict to line-index map
description: multiboard_gapfill.py patch renamed replacements to line_map
resource: agentmemory://observation/obs_muplg9ei_70ac01f87295
tags: ["Python variable rename", "Z-shift plan", "line_map / replacements", "Pyright reportUndefinedVariable", "gcode stacked prints", "file_edit"]
timestamp: 2026-10-01T13:52:45.206872+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

The patch refactored the separator Z-shift logic so each shifted line within a block gets its own entry in line_map instead of storing a list under the block start line. Other code still references the old `replacements` name, producing Pyright undefined-variable errors that need fixing.

## Facts
- File patched: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py around line 537
- Variable `replacements` renamed to `line_map`
- Structure changed from {block_start: [shifted_lines]} to flat {line_index: replacement_line} for whole blocks
- Log count changed from len(replacements) to len({i for i in line_map}) counting unique line indices
- LSP/Pyright reports `replacements` undefined at lines 621:17 and 623:33 (reportUndefinedVariable)
- Lint status ok; patch success true

## Concepts
- Python variable rename
- Z-shift plan
- line_map / replacements
- Pyright reportUndefinedVariable
- gcode stacked prints

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 5 · Confidence: 1_
