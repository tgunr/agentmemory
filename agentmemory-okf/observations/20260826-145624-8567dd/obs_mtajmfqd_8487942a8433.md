---
type: FileRead
title: STL measurement reference for OpenSCAD reverse engineering
description: Skill reference openscad-printable explains using trimesh to measure existing STL geometry
resource: agentmemory://observation/obs_mtajmfqd_8487942a8433
tags: ["trimesh STL measurement", "OpenSCAD reverse engineering", "thread pitch extraction", "watertight mesh validation", "cross-section radius profiling", "fileread"]
timestamp: 2026-08-26T20:25:19.139920+00:00
source: agentmemory
session_id: 20260826_145624_8567dd
importance: 4
confidence: 1
---
# Summary

A skill reference for openscad-printable was loaded, documenting how to measure an existing STL to recover CAD parameters such as body diameter and thread pitch. The guidance is procedural and uses trimesh for geometry inspection, radius profiling, thread crest histogram analysis, and watertightness/component validation.

## Facts
- The openscad-printable skill reference uses trimesh to measure existing STL files and reverse-engineer design parameters; it warns that trimesh auto-detects binary and ASCII STL, so never assume ASCII because attachment STLs are usually binary.
- Basic load and inspection code uses trimesh.load_mesh("part.stl") and reports vertex count, face count, bounds minimum and maximum, is_watertight, and component count via len(m.split(only_watertight=False)).
- Radius-vs-height cross-section profiling centers on the cylinder axis using the bottom-face centroid, subtracts the center from vertices, samples radius at multiple Z heights with a vertical tolerance of 0.6, and treats the maximum radius at each height as outer diameter divided by 2; the body is the region where radius is constant.
- Thread pitch is extracted from a crest-z histogram: it filters near-thread-root vertices around an example root radius of 9.6 with tolerance 0.5 and crest vertices with radius greater than r.max() minus 0.3, builds a 40-bin histogram of crest Z values, then uses Z bins with many crest vertices as thread turns and the difference between successive peaks as pitch; the reference gives an example dominant spacing of 1.13 mm.
- Thread major and minor radii are read from the radius-vs-height sample in the threaded zone: r_max approximates major radius, 2*r_max approximates major diameter, and r_min approximates minor or root radius.
- Final printable validation gates assert m.is_watertight and that the mesh has exactly one component via len(m.split(only_watertight=False)) == 1, then print height in millimeters and inches by dividing Z extent by 25.4.

## Concepts
- trimesh STL measurement
- OpenSCAD reverse engineering
- thread pitch extraction
- watertight mesh validation
- cross-section radius profiling

## Files
- `references/stl-measurement.md`
- `/Users/davec/.hermes/skills/software-development/openscad-printable/references/stl-measurement.md`

_Importance: 4 · Confidence: 1_
