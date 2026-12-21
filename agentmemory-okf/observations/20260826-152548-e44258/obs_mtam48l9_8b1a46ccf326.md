---
type: discovery
title: Standoff STL mesh analysis: non-watertight with 164 components
description: Trimesh validation of /Users/davec/standoff_project/threaded_standoff_with_indicator.stl
resource: agentmemory://observation/obs_mtam48l9_8b1a46ccf326
tags: ["trimesh", "STL mesh validation", "watertight check", "mesh component fragmentation", "bump geometry", "threaded standoff", "discovery"]
timestamp: 2026-08-26T21:35:08.921929+00:00
source: agentmemory
session_id: 20260826_152548_e44258
importance: 6
confidence: 1
---
# Summary

A trimesh analysis was run to validate the threaded standoff STL with an indicator band. Overall features are mostly correct (12 bumps, no open edges, solid bottom plug), but the mesh is non-watertight and fragments into 164 components due to many tiny 1-2 face shells around the band/bump region. Vertex radii in the band also exceed expectations on the high side and drop below the body surface on the low side, indicating the band includes internal/bore geometry and fragmented shells.

## Facts
- Mesh is not watertight; body_count is 1 but split() yields 164 components
- Overall mesh size: height 31.700 mm, width 52.784 mm
- Indicator band z=14-22: vertex radius min 15.991 mm (expected ~19.892 body surface) and max 26.392 mm (expected ~23.89 bump tips)
- 3376 ring vertices with r>=19.5 span r=[19.52, 26.39]; 2077 vertices have r>22 and 515 have r<18.5 (near bore)
- 12 bumps detected as expected; open edges 0; bottom plug solid: True
- 163 tiny 1-2 face fragments lie at r=[21.8,26.4], z=[15.7,29.7]; main component has 16112 faces, r=[16.0,26.4], z=[0.0,31.7]

## Concepts
- trimesh
- STL mesh validation
- watertight check
- mesh component fragmentation
- bump geometry
- threaded standoff

## Files
- `/Users/davec/standoff_project/threaded_standoff_with_indicator.stl`

_Importance: 6 · Confidence: 1_
