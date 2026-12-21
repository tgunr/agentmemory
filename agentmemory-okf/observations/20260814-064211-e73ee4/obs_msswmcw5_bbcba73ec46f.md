---
type: CommandRun
title: OpenSCAD test shows Gridfinity scoop is upside-down
description: Marker-cube geometry test of _compartment_scoop orientation in module_gridfinity_cup.scad
resource: agentmemory://observation/obs_msswmcw5_bbcba73ec46f
tags: ["OpenSCAD", "Gridfinity cup module", "compartment scoop orientation", "STL vertex analysis", "difference/mirror geometry transformation", "scoop_percent parameter", "commandrun"]
timestamp: 2026-08-14T12:09:19.298979+00:00
source: agentmemory
session_id: 20260814_064211_e73ee4
importance: 6
confidence: 1
---
# Summary

A geometric probe was built to determine whether the Gridfinity cup compartment scoop is rendered right-side-up: two marker cubes at the top (z≈28) and bottom (z≈2) of the front wall were subtracted-from by the mirrored scoop. The STL vertex check shows the TOP marker was completely eliminated (0 verts) while the BOTTOM marker survived (21 verts), proving the scoop carves the top of the cavity and therefore has inverted orientation. The mirror([0,1,0]) + translate placement of _compartment_scoop needs correcting.

## Facts
- Test dir: /tmp/gfe_test, output STL written to /tmp/stl/mark.stl using /opt/homebrew/bin/openscad
- mark.scad includes <modules/module_gridfinity_cup.scad> with params inner_width=42, inner_depth=42, cavity_height=30, floorht=0.8, scoop_percent=1
- Two 20x4x4 marker cubes placed in the +Y front wall: TOP marker at z=28, BOTTOM marker at z=2, then difference() subtracts the scoop geometry
- Scoop subtracted via translate([0,0,floorht + 2*cavity_height]) mirror([0,1,0]) _compartment_scoop([inner_width, inner_depth, 2*cavity_height], scoop_percent)
- Python vertex analysis of mark.stl: TOP marker verts remaining = 0, BOTTOM marker verts remaining = 21
- Interpretation per the test's own criteria: 0 TOP verts means the scoop carved the TOP marker, i.e. the scoop is upside-down / WRONG orientation (expected BOTTOM to be carved)
- OpenSCAD reported 44 facets for the difference result; exit code 0

## Concepts
- OpenSCAD
- Gridfinity cup module
- compartment scoop orientation
- STL vertex analysis
- difference/mirror geometry transformation
- scoop_percent parameter

## Files
- `/tmp/gfe_test/mark.scad`
- `/tmp/gfe_test/modules/module_gridfinity_cup.scad`
- `/tmp/stl/mark.stl`

_Importance: 6 · Confidence: 1_
