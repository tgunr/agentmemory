---
type: CommandRun
title: Lua geometry test reveals rails placed outside tile outline
description: Testing inset_from_poly for rail corners against tile outline
resource: agentmemory://observation/obs_muposxnw_52d0d6e39999
tags: ["geometry inset calculation", "rail placement bug", "polygon containment", "commandrun"]
timestamp: 2026-10-01T15:26:35.369626+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 7
confidence: 1
---
# Summary

A Lua test checked whether each rail's four corners maintain at least 6mm inset from the tile's outline polygon. All four rails reported deeply negative worst-inset values (-194 to -199), indicating they are positioned far outside the tile boundary rather than safely inside it. This suggests a bug in rail placement or in the inset_from_poly geometry calculation that needs investigation.

## Facts
- Tile built with tile_size=200, sides=8, hole_pitch=20, hole_dia=3.2, hole_inset=6, rail_count=4, rail_len=20, rail_width=10, rail_depth=3
- inradius=100.0, nrails=4
- Rail 1 at (0.0,-89.0): worst inset -194.000
- Rail 2 at (0.0,89.0): worst inset -194.000
- Rail 3 at (-89.0,0.0): worst inset -199.000
- Rail 4 at (89.0,0.0): worst inset -199.000
- All 4 rails fail the 6mm minimum inset threshold; negative values indicate rails are far outside the polygon

## Concepts
- geometry inset calculation
- rail placement bug
- polygon containment

## Files
- `lib/geometry.lua`

_Importance: 7 · Confidence: 1_
