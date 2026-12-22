---
type: file_edit
title: Update Prusa XL M82/M83 documentation in SKILL.md
description: Clarified which scripts refuse vs support absolute extrusion mode
resource: agentmemory://observation/obs_mupk5xeb_7ef86821700a
tags: ["G-code M82/M83 extrusion modes", "insert_gap_layer.py", "multiboard_gapfill.py", "SKILL.md documentation", "file_edit"]
timestamp: 2026-10-01T13:16:43.472938+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 3
confidence: 1
---
# Summary

A documentation patch refined the Prusa XL file facts section in SKILL.md, distinguishing that insert_gap_layer.py rejects absolute-E (M82) files while multiboard_gapfill.py handles both M83 and M82 via absolute-E rebase. This clarifies script capabilities for multi-tool stacked prints.

## Facts
- Edited /Users/davec/.hermes/skills/gcode-stacked-prints/SKILL.md via patch tool
- Replaced generic "The script refuses M82 (absolute) files" with specific: insert_gap_layer.py refuses M82 files; multiboard_gapfill.py supports both M83 and M82 (absolute-E rebase)
- Relative extrusion remains M83 in startup; E tokens are per-move deltas copied verbatim
- Lint status: skipped (no linter for .md files)

## Concepts
- G-code M82/M83 extrusion modes
- insert_gap_layer.py
- multiboard_gapfill.py
- SKILL.md documentation

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/SKILL.md`

_Importance: 3 · Confidence: 1_
