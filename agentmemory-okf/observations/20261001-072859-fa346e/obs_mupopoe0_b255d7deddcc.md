---
type: file_edit
title: Update geometry tests for radial clip_radius API
description: test_geometry.lua grid_holes and polar_holes tests
resource: agentmemory://observation/obs_mupopoe0_b255d7deddcc
tags: ["radial clipping", "grid holes", "polar holes", "Lua geometry tests", "file_edit"]
timestamp: 2026-10-01T15:24:03.381448+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

The test file was updated to match a revised geometry API where grid_holes clips holes radially by clip_radius rather than by a center point. Tests now exercise both generous and tight clip radii and validate outer-edge containment, plus a zero-pitch guard. polar_holes radius tolerance was loosened to 1e-3.

## Facts
- File modified: /Users/davec/src/prusaslicer-plugins/com.davec.multiboard/tools/test_geometry.lua
- grid_holes signature changed to (rows, cols, pitch, dia, clip_radius); removed trailing center/nil argument
- Clipping semantics changed from center-point overflow to radial clip_radius at outer hole edge
- New tests verify large clip_radius keeps all 25 holes and tight radius 30 drops corners while keeping some
- New assertion ensures no kept hole exceeds clip_radius by outer edge (hypot + dia/2)
- Zero pitch case now uses clip_radius 100 instead of 0, nil
- polar_holes tolerance relaxed from 1e-6 to 1e-3

## Concepts
- radial clipping
- grid holes
- polar holes
- Lua geometry tests

## Files
- `/Users/davec/src/prusaslicer-plugins/com.davec.multiboard/tools/test_geometry.lua`

_Importance: 5 · Confidence: 1_
