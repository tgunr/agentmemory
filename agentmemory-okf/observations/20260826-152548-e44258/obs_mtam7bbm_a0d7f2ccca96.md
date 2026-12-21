---
type: CommandRun
title: STL mesh analysis of threaded standoff with indicator
description: Python/trimesh validation of /Users/davec/standoff_project/threaded_standoff_with_indicator.stl
resource: agentmemory://observation/obs_mtam7bbm_a0d7f2ccca96
tags: ["trimesh", "STL mesh analysis", "3D geometry validation", "pyglet missing dependency", "commandrun"]
timestamp: 2026-08-26T21:37:32.432298+00:00
source: agentmemory
session_id: 20260826_152548_e44258
importance: 5
confidence: 1
---
# Summary

A trimesh script validated an STL standoff part, confirming watertight geometry, 12 indicator bumps, and no open edges. However, bump tips exceed the expected radius (26.54 vs 24.0 mm) and 515 vertices appear near the bore where none should exist. The visualization call failed due to a missing pyglet module, though the process exited with code 0.

## Facts
- Mesh is watertight with 1 component, genus 2, 42298 faces and 21151 vertices
- Dimensions: height 31.700 mm, width 53.078 mm; 0 open edges; bottom plug solid
- 12 bumps detected as expected; smooth reference surface spans 360.0° with 3713 vertices
- Discrepancies: max band radius 26.539 mm (expected ~24.0 bump tips); 515 vertices near bore r<18 (expected 0)
- mesh.show() raised ModuleNotFoundError: No module named 'pyglet'; script exit code was 0

## Concepts
- trimesh
- STL mesh analysis
- 3D geometry validation
- pyglet missing dependency

## Files
- `/Users/davec/standoff_project/threaded_standoff_with_indicator.stl`
- `/private/tmp/hermes_exec_c388ce9160b7/script.py`

_Importance: 5 · Confidence: 1_
