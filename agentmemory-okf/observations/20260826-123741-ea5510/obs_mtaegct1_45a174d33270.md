---
type: file_write
title: Wrote STL-to-OpenSCAD reverse-engineering reference
description: Skill reference added to openscad-cad for parametric recreation of binary STL parts
resource: agentmemory://observation/obs_mtaegct1_45a174d33270
tags: ["STL reverse engineering", "trimesh measurement", "OpenSCAD parametric modeling", "helical thread", "watertight mesh", "PolySet Manifold conversion error", "file_write"]
timestamp: 2026-08-26T18:00:37.331285+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 5
confidence: 1
---
# Summary

A skill reference was written to document how to reverse-engineer a binary STL into a parametric OpenSCAD replacement. It captures measurement pitfalls such as distinguishing body diameter from thread crest and warns that inferred thread pitch is unreliable. The reference provides a verified OpenSCAD helix recipe and export and verification guidance.

## Facts
- Created /Users/davec/.hermes/skills/software-development/openscad-cad/references/stl-reverse-engineering.md with a workflow for modifying a part when only a binary .stl mesh exists.
- Measurement uses trimesh plus numpy, not OpenSCAD; STLs often use absolute world coordinates, so the cylindrical axis is the XY bounding-box center, not the vertex centroid or mean.
- Radial profile is split into outer and inner walls using percentiles (92nd for body OD or thread crest, 8th for bore or thread root) across Z slices.
- Critical pitfall: body OD was 34.29 mm (r=17.146) while thread major diameter was 20.89 mm (r=10.445); thread crest must be measured separately in the threaded Z zone to avoid an undersized thread.
- Do not recenter before measuring; a hollow tube's vertex mean shifts the axis and corrupts every radius. Detect female threads by periodic or helical sawtooth in r versus angle at fixed Z, whereas a smooth bore is flat; a constant about 37 mm bore with zero angular variation is a cover or cap, not a mating thread.
- Thread pitch from a mesh is unreliable: crude z-gap methods returned 0.032, 1.13, and 4.2 mm for the same thread. When matching an existing thread, boolean-extract and reuse the original threaded top from the source STL; otherwise tell the user the pitch is uncertain.
- OpenSCAD helix recipe uses linear_extrude with twist=360*turns, slices=180, and a tooth polygon; this yields a single watertight component. Do not hand-build with rotate_extrude plus polyhedron ridges because it fails with PolySet -> Manifold conversion failed: NotManifold.
- int() is not a valid OpenSCAD function; slices=int(...) warns and ignores the argument, so use an integer literal such as slices=180. About 100k faces is fine for PrusaSlicer; do not decimate with trimesh.simplify or fast_simplification because it breaks watertightness into multi-component holes.
- Deliver both the .scad and .stl, and verify the delivered file by loading it and asserting watertightness and identical measurements.

## Concepts
- STL reverse engineering
- trimesh measurement
- OpenSCAD parametric modeling
- helical thread
- watertight mesh
- PolySet Manifold conversion error

## Files
- `/Users/davec/.hermes/skills/software-development/openscad-cad/references/stl-reverse-engineering.md`

_Importance: 5 · Confidence: 1_
