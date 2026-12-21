---
type: CommandRun
title: STL inspection of threaded standoff with indicator band
description: Python/trimesh analysis of /Users/davec/standoff_project/threaded_standoff_with_indicator.stl
resource: agentmemory://observation/obs_mtam1jf8_b2d1538597b7
tags: ["trimesh", "STL mesh inspection", "watertight geometry check", "radial vertex analysis", "bump detection", "commandrun"]
timestamp: 2026-08-26T21:33:02.991501+00:00
source: agentmemory
session_id: 20260826_152548_e44258
importance: 5
confidence: 1
---
# Summary

The script inspected a threaded standoff STL with an indicator band using trimesh and numpy. It found the expected 12 bumps and a bottom plug, but the mesh is not watertight despite having zero open edges, indicating a possible non-manifold or other mesh integrity issue.

## Facts
- Loaded mesh from /Users/davec/standoff_project/threaded_standoff_with_indicator.stl with trimesh.
- Watertight: False; body_count: 1.
- mesh.euler_number: 58 (script labels this as genus).
- Overall mesh bounds give height 31.700 mm and width 49.999 mm.
- Indicator band vertices are those with z between 14 and 22 mm; observed radial distances min 4.000 mm and max 25.009 mm.
- Expected reference radii were about 19.892 mm for the body surface and about 24.0 mm for bump tips.
- 1875 band vertices have radial distance below 18.5 mm, and 675 have radial distance above 22 mm.
- Sampling every 30 degrees found 12 bumps, matching the expected 12.
- A section at z=5 with normal +z returned a non-None bottom plug.
- Open edges count: 0.

## Concepts
- trimesh
- STL mesh inspection
- watertight geometry check
- radial vertex analysis
- bump detection

## Files
- `/Users/davec/standoff_project/threaded_standoff_with_indicator.stl`

_Importance: 5 · Confidence: 1_
