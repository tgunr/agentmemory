---
type: file_edit
title: Reorder hatch fills by area in dxf-colorize
description: Patch to /Users/davec/usr/bin/dxf-colorize around line 259
resource: agentmemory://observation/obs_mujm2ell_84fc3b235f59
tags: ["hatch fill ordering", "z-order", "area sorting", "dxf-colorize", "file_edit"]
timestamp: 2026-09-27T09:23:21.318635+00:00
source: agentmemory
session_id: 20260926_160752_004ce7
importance: 5
confidence: 1
---
# Summary

The patch restructured the hatch-filling loop so closed, non-frame items are pre-filtered and sorted by descending area before being drawn. This ensures larger shapes are hatched first and smaller shapes render on top, adjusting z-order in the DXF output.

## Facts
- Modified /Users/davec/usr/bin/dxf-colorize via patch
- Replaced simple `for it, c in zip(items, colors)` hatch loop with filtered + sorted `fill_items`
- Filter: `it['closed'] and not it['is_frame']`
- Sort key: `key=lambda t: -t[0]['area']` (descending area)
- Comment: "# big shapes first = small on top"
- Patch applied successfully; lint skipped (no linter for files)

## Concepts
- hatch fill ordering
- z-order
- area sorting
- dxf-colorize

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 5 · Confidence: 1_
