---
type: CommandRun
title: OpenSCAD-to-STL comparison revealed non-manifold geometry and height mismatch
description: Compared generated threaded_standoff.scad STL against delivered threaded_standoff_extended.stl
resource: agentmemory://observation/obs_mtaiiiif_7ad3de3193ad
tags: ["OpenSCAD STL export", "non-manifold mesh", "trimesh geometry comparison", "threaded standoff", "commandrun"]
timestamp: 2026-08-26T19:54:16.500870+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 5
confidence: 1
---
# Summary

Ran OpenSCAD to export threaded_standoff.scad to STL and compared it against the delivered threaded_standoff_extended.stl using trimesh. The SCAD export produced a non-manifold, non-closed mesh with only 289 vertices and height 32.01 mm, far shorter than the delivered 59.18 mm part, despite matching body OD. The comparison script failed because its thread-region filter (z > 35) found no vertices in the short SCAD mesh, confirming the geometry is incomplete.

## Facts
- OpenSCAD render emitted "PolySet -> Manifold conversion failed: NotManifold" and "Input mesh is not closed!" warnings
- Generated SCAD STL: 289 vertices, 574 faces, height 32.01 mm, body OD 34.29 mm
- Delivered STL: 4329 vertices, 8600 faces, height 59.18 mm, body OD 34.29 mm
- SCAD echo shows EXT = 12.7 mm and total height = 58.48 mm, but rendered height is only 32.01 mm
- Python comparison script crashed with ValueError: zero-size array to reduction operation maximum at line 20, because filtering SCAD vertices at z > 35 returned an empty array (SCAD height only 32 mm)
- Pipeline exit_code 0 is misleading; the hint instructs to treat the run as FAILED and re-run without piping
- Body OD matches between SCAD and delivered STL (34.29 mm), but heights differ significantly (32.01 mm vs 59.18 mm)

## Concepts
- OpenSCAD STL export
- non-manifold mesh
- trimesh geometry comparison
- threaded standoff

## Files
- `/Users/davec/standoff_project/threaded_standoff.scad`
- `/tmp/threaded_standoff_from_scad.stl`
- `/Users/davec/standoff_project/threaded_standoff_extended.stl`

_Importance: 5 · Confidence: 1_
