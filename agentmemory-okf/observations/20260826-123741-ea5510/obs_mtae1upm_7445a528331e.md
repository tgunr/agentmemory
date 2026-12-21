---
type: file_write
title: STL measurement reference added to openscad-printable skill
description: Created references/stl-measurement.md with trimesh-based techniques for inferring CAD parameters from existing STL files.
resource: agentmemory://observation/obs_mtae1upm_7445a528331e
tags: ["trimesh", "STL reverse engineering", "thread pitch measurement", "mesh watertightness validation", "OpenSCAD", "3D printing", "file_write"]
timestamp: 2026-08-26T17:49:20.696640+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 5
confidence: 1
---
# Summary

A reference document was added to the openscad-printable skill explaining how to measure existing STL geometry with trimesh to infer CAD parameters. It covers cross-section diameter estimation, thread pitch via crest-Z histograms, and watertight/single-component validation before printing.

## Facts
- Skill is openscad-printable; the new reference file is references/stl-measurement.md at /Users/davec/.hermes/skills/software-development/openscad-printable/references/stl-measurement.md.
- Use trimesh, which auto-detects binary and ASCII STL; attachment STLs are usually binary, so never assume ASCII.
- Center the mesh on the cylinder axis using the bottom-face centroid, then sample radius at multiple Z heights; maximum radius gives outer/major diameter, and constant-radius regions identify the body.
- Thread pitch is estimated from a crest-Z histogram: Z bins with many crest vertices indicate thread turns, and the difference between successive peaks gives pitch; the example dominant spacing is 1.13 mm.
- Thread major radius is approximately r_max, major diameter is 2*r_max, and minor/root radius is approximately r_min.
- Final validation checks assert the mesh is watertight and has exactly one component, then reports height in mm and inches by dividing mm by 25.4.

## Concepts
- trimesh
- STL reverse engineering
- thread pitch measurement
- mesh watertightness validation
- OpenSCAD
- 3D printing

## Files
- `/Users/davec/.hermes/skills/software-development/openscad-printable/references/stl-measurement.md`

_Importance: 5 · Confidence: 1_
