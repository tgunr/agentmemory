---
type: CommandRun
title: Lua probe of multiboard geometry inset and grid span
description: Testing geometry.lua inset values and grid extent in the com.davec.multiboard plugin
resource: agentmemory://observation/obs_mupotwqm_97610f19069e
tags: ["Lua geometry library", "polygon inset offset computation", "grid pitch and span calculation", "PrusaSlicer multiboard plugin", "commandrun"]
timestamp: 2026-10-01T15:27:20.826388+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

A Lua probe ran against the multiboard plugin's geometry module to verify polygon inset behavior and grid sizing before adjusting fitting logic. Results show inset values of essentially 6 at both probe points, meaning fits() requires at least that inset, and that a pitch-20 grid only reaches plus/minus 80 with 5 cells while 9 cells are needed for plus/minus 94. The security scan flagged the dynamically composed command but smart approval allowed it to run successfully.

## Facts
- Lua script loaded ./lib/geometry.lua via package.path and called ngon_points(8,200) followed by inset_from_poly at (10,-94) and (0,-94).
- inset_from_poly(oct,10,-94) returned 5.9999999999999947 and inset_from_poly(oct,0,-94) returned 5.9999999999999929, both effectively 6.
- Script conclusion: fits() needs inset(6), so the corner at (10,-94) sits right at the threshold.
- With usable_outer=94 and pitch=20, floor(94/20)+1 yields 5 cells, i.e. extent plus/minus 80.
- Needed span to cover plus/minus 94 is 9 cells (2*floor(94/20)+1), not 5.
- Command was flagged by Tirith security scan (HIGH: unresolved nested executable body, incomplete nested command analysis) and auto-approved by smart approval; exit code 0.

## Concepts
- Lua geometry library
- polygon inset offset computation
- grid pitch and span calculation
- PrusaSlicer multiboard plugin

## Files
- `~/src/prusaslicer-plugins/com.davec.multiboard/lib/geometry.lua`

_Importance: 5 · Confidence: 1_
