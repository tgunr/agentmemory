---
type: CommandRun
title: Checked outer surface radius of base_centered.stl at indicator band height
description: Python/trimesh analysis of original mesh geometry
resource: agentmemory://observation/obs_mtakgnmg_07d1622c5119
tags: ["trimesh", "numpy", "STL mesh analysis", "radial measurement", "standoff project", "commandrun"]
timestamp: 2026-08-26T20:48:49.045063+00:00
source: agentmemory
session_id: 20260826_152548_e44258
importance: 4
confidence: 1
---
# Summary

Ran a Python script using trimesh and numpy to inspect the original base_centered.stl mesh. It measured radial extent at z=14-28 (covering the indicator band height) and overall bounds, confirming outer surface radius ~19.9 mm and inner bore ~16.0 mm in that band, with overall z extent 0-19 mm and max radius 25.0 mm. This verifies the geometry against the indicator band design parameters.

## Facts
- Loaded /Users/davec/standoff_project/base_centered.stl with trimesh
- Original body at z=14-28: Max r 19.892 mm (outer surface), Min r 15.991 mm (inner bore)
- Original bounds z: 0.000 to 19.000 mm
- Overall r max of original: 25.009 mm
- Indicator band world-coordinate z range is EXT+3 to EXT+3+12 = 15.7 to 27.7 mm (EXT=12.7)
- Code executed successfully with exit_code 0, duration 10.73s

## Concepts
- trimesh
- numpy
- STL mesh analysis
- radial measurement
- standoff project

## Files
- `/Users/davec/standoff_project/base_centered.stl`

_Importance: 4 · Confidence: 1_
