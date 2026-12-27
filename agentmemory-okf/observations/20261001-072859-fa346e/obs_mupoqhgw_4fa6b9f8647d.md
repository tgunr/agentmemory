---
type: CommandRun
title: Check stray format verbs and compute rail extents for multiboard tile
description: PrusaSlicer plugin com.davec.multiboard geometry verification
resource: agentmemory://observation/obs_mupoqhgw_4fa6b9f8647d
tags: ["Lua geometry", "rail extent", "format string verbs", "PrusaSlicer plugin", "commandrun"]
timestamp: 2026-10-01T15:24:41.069271+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

Verified the geometry of an 8-sided multiboard tile: rails extend slightly beyond the inradius (101.0 vs 100.0), and confirmed the codebase guards against stray '%%' format verbs in macro output. The small protrusion may matter for tile adjacency or wall clearance.

## Facts
- grep found '%%' references in tools/test_geometry.lua:154 and lib/macros.lua:77
- test_geometry.lua:154 asserts no stray format verbs in output ("found %% in output")
- macros.lua:77 comments that '%%' in format strings collapses to '%'
- Tile built with tile_size=200, sides=8, hole_pitch=20, hole_dia=3.2, hole_inset=6, rail_count=4, rail_len=20, rail_width=10, rail_depth=3
- Inradius = 100.0
- Max rail extent (circle approx) = 101.00520819205592 across 16 rails
- Rails protrude ~1.0 units beyond the tile inradius

## Concepts
- Lua geometry
- rail extent
- format string verbs
- PrusaSlicer plugin

## Files
- `tools/test_geometry.lua`
- `lib/macros.lua`
- `lib/geometry.lua`

_Importance: 5 · Confidence: 1_
