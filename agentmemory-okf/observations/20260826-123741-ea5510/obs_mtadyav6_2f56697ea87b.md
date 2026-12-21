---
type: CommandRun
title: Update standoff SCAD params (EXT=12.7), re-render and verify STL
description: Raised resolution and bottom extension, confirmed watertight single-component mesh
resource: agentmemory://observation/obs_mtadyav6_2f56697ea87b
tags: ["OpenSCAD parametric modeling", "threaded standoff", "STL mesh verification", "watertight mesh", "tessellation resolution ($fn, slices)", "trimesh", "inch-to-mm conversion", "commandrun"]
timestamp: 2026-08-26T17:46:35.007838+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 4
confidence: 1
---
# Summary

Modified the parametric threaded standoff OpenSCAD file to lengthen the bottom extension to 12.7 mm (1/2 inch) and raise tessellation resolution ($fn=96, slices=180), then re-rendered to STL. Verification with trimesh confirmed a watertight, single-body mesh of 107150 faces at 59.18 mm total height and 34.29 mm body diameter, validating the new geometry for printing.

## Facts
- Edited /tmp/threaded_standoff.scad: EXT changed from 10.0 to 12.7 (1/2 inch; note 1/4" = 6.35 mm)
- Resolution increased: $fn from 72 to 96, slices from 160 to 180
- OpenSCAD render succeeded (Status: NoError)
- Mesh stats: Genus 179, Vertices 53219, Facets 107150
- trimesh verification: Watertight True, 107150 faces, 1 component
- Resulting height 59.18 mm = 2.33 in; printed ECHO: BASE_H 32.7, EXT 12.7, total 59.18
- Body diameter: 34.29 mm
- trimesh load path: /tmp/threaded_standoff.stl; output STL at /tmp/threaded_standoff.stl

## Concepts
- OpenSCAD parametric modeling
- threaded standoff
- STL mesh verification
- watertight mesh
- tessellation resolution ($fn, slices)
- trimesh
- inch-to-mm conversion

## Files
- `/tmp/threaded_standoff.scad`
- `/tmp/threaded_standoff.stl`

_Importance: 4 · Confidence: 1_
