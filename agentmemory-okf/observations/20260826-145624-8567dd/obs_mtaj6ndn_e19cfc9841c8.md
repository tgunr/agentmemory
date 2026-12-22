---
type: CommandRun
title: OpenSCAD build and trimesh verification of threaded standoff STL
description: Compiled threaded_standoff.scad to STL and verified mesh geometry
resource: agentmemory://observation/obs_mtaj6ndn_e19cfc9841c8
tags: ["OpenSCAD", "STL mesh", "trimesh", "3D model verification", "CAD", "commandrun"]
timestamp: 2026-08-26T20:13:02.552610+00:00
source: agentmemory
session_id: 20260826_145624_8567dd
importance: 5
confidence: 1
---
# Summary

A Python subprocess invoked OpenSCAD to render threaded_standoff.scad into an STL file, then loaded the result with trimesh for geometric verification. The mesh is watertight and manifold with 8116 faces, standing 31.70 mm tall with a 50.00 mm flange OD. Thread region verification confirms a major diameter of ~39.78 mm and minor diameter of ~31.98 mm over z=15.73 to 31.70 mm.

## Facts
- OpenSCAD compiled /Users/davec/standoff_project/threaded_standoff.scad to /Users/davec/standoff_project/threaded_standoff_extended.stl with return code 0
- OpenSCAD reported 4060 vertices, 8116 facets, manifold, Genus 0, NoError
- trimesh verified mesh is watertight with 8116 faces
- Mesh height: 31.70 mm (1.248 in), Flange OD: 50.00 mm
- Thread major diameter: 39.783 mm, minor diameter: 31.981 mm
- Thread z range: 15.73 .. 31.70 mm

## Concepts
- OpenSCAD
- STL mesh
- trimesh
- 3D model verification
- CAD

## Files
- `/Users/davec/standoff_project/threaded_standoff.scad`
- `/Users/davec/standoff_project/threaded_standoff_extended.stl`

_Importance: 5 · Confidence: 1_
