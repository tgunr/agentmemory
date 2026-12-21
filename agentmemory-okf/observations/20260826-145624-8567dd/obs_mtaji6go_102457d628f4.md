---
type: CommandRun
title: Final verification of threaded standoff STL mesh
description: Trimesh validation of watertightness, plug solidity, thread geometry, volume
resource: agentmemory://observation/obs_mtaji6go_102457d628f4
tags: ["trimesh mesh validation", "watertight STL", "3D printing part verification", "thread geometry measurement", "bottom plug solidity check", "螺纹几何验证", "commandrun"]
timestamp: 2026-08-26T20:22:00.501361+00:00
source: agentmemory
session_id: 20260826_145624_8567dd
importance: 5
confidence: 1
---
# Summary

Ran a final trimesh verification script on the extended threaded standoff STL confirming a watertight mesh (7884 faces, 3944 vertices), 31.70 mm height, 50.00 mm flange OD, and a solid bottom plug evidenced by 192 side-wall faces spanning z=0 to z=12.7. The thread-region sampling showed inner diameter consistently ~36.31-36.33 mm and outer diameter flat near 39.77 mm from z=18 to z=30, which indicates the thread geometry may be nearly cylindrical rather than a distinct thread profile. Total volume 24077.89 mm^3 is consistent with the added solid plug plus the original part.

## Facts
- Mesh file: /Users/davec/standoff_project/threaded_standoff_extended.stl
- is_watertight: True; Faces: 7884; Vertices: 3944
- Height: 31.70 mm = 1.248 in; Flange OD: 50.00 mm
- Bottom plug side wall faces spanning z=0 to z=12.7: 192, so bottom plug is solid (YES)
- Thread region (z > 15.7) diameters: z=16 outer 49.998 / inner 36.312; z=18..30 outer ~39.764-39.783 / inner ~36.312-36.327
- Thread OD oscillates only ~0.02 mm (39.764-39.783), suggesting thread profile is very shallow/possibly missing
- Total volume: 24077.89 mm^3, compared against expected solid plug ~13150 mm^3 plus original body
- Exit code 0, no errors

## Concepts
- trimesh mesh validation
- watertight STL
- 3D printing part verification
- thread geometry measurement
- bottom plug solidity check
- 螺纹几何验证

## Files
- `/Users/davec/standoff_project/threaded_standoff_extended.stl`

_Importance: 5 · Confidence: 1_
