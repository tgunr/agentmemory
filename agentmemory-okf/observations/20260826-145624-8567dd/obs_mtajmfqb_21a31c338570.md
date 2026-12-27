---
type: subagent
title: STL reverse-engineering to parametric OpenSCAD skill
description: Viewed skill "openscad-cad" from references/stl-reverse-engineering.md
resource: agentmemory://observation/obs_mtajmfqb_21a31c338570
tags: ["STL reverse engineering", "OpenSCAD parametric modeling", "trimesh mesh measurement", "linear_extrude twist helix", "watertight manifold mesh", "subagent"]
timestamp: 2026-08-26T20:25:19.136723+00:00
source: agentmemory
session_id: 20260826_145624_8567dd
importance: 5
confidence: 1
---
# Summary

Viewed the openscad-cad skill document describing a reverse-engineering workflow for converting binary STL meshes into parametric OpenSCAD models. The skill covers measurement pitfalls (body vs thread diameter, bbox-center axis), OpenSCAD helix generation, manifold/watertightness warnings, and delivery/verification practices.

## Facts
- Skill name: openscad-cad; file: references/stl-reverse-engineering.md
- Method: load STL with trimesh+numpy, measure bounding-box-center axis (not centroid) for true cylindrical axis
- Measure outer diameter via 92nd percentile radius and inner diameter via 8th percentile radius per Z slice
- Body OD ≠ thread diameter; measure thread crest (max radius in threaded Z-zone) separately
- OpenSCAD helix recipe: linear_extrude with twist=360*turns and slices=N (integer literal, not int())
- Avoid rotate_extrude+polyhedron ridges (NotManifold failure) and trimesh simplification (breaks watertightness)
- Deliver both .scad and .stl; verify output matches source measurements

## Concepts
- STL reverse engineering
- OpenSCAD parametric modeling
- trimesh mesh measurement
- linear_extrude twist helix
- watertight manifold mesh

## Files
- `references/stl-reverse-engineering.md`

_Importance: 5 · Confidence: 1_
