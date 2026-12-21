---
type: CommandRun
title: Scoop orientation test: scoop carves TOP (upside-down, WRONG)
description: Marker-cube probe of _compartment_scoop direction in Gridfinity cup module
resource: agentmemory://observation/obs_msswot1b_85c44711ba58
tags: ["OpenSCAD", "Gridfinity cup module", "compartment scoop geometry", "scoop orientation test", "mirror transform", "STL vertex inspection", "_compartment_scoop", "commandrun"]
timestamp: 2026-08-14T12:11:13.525695+00:00
source: agentmemory
session_id: 20260814_064211_e73ee4
importance: 6
confidence: 1
---
# Summary

A minimal OpenSCAD probe harness validated which wall region the compartment scoop carves by embedding marker cubes at the cavity top and bottom and diffing them against the scoop solid. The render shows the TOP marker fully consumed (0 vertices) while the BOTTOM marker survives (21 vertices), proving the scoop orientation is inverted. This establishes that the mirror/translation applied to _compartment_scoop produces an upside-down scoop, so a sign/axis flip is required in module_gridfinity_cup.scad.

## Facts
- Test file /tmp/gfe_test/mark.scad includes <modules/module_gridfinity_cup.scad> with inner_width=42, inner_depth=42, cavity_height=30, floorht=0.8, scoop_percent=1
- Two 20x4x4 marker cubes at z=28 (TOP) and z=2 (BOTTOM); difference subtracts the scoop placed at translate([0,0,floorht+cavity_height]) with mirror([0,1,0])
- Rendered with /opt/homebrew/bin/openscad to /tmp/stl/mark3.stl (32 facets reported)
- Vertex-count analysis: TOP marker verts remaining = 0, BOTTOM marker verts remaining = 21
- Interpretation per test harness: 0 remaining at TOP means the scoop carved the TOP region = WRONG/upside-down; correct behavior would remove the BOTTOM marker (0 BOTTOM verts)
- Conclusion: the mirror([0,1,0]) placement of _compartment_scoop is inverted — it must be flipped to carve near the floor instead of near the cavity top

## Concepts
- OpenSCAD
- Gridfinity cup module
- compartment scoop geometry
- scoop orientation test
- mirror transform
- STL vertex inspection
- _compartment_scoop

## Files
- `/tmp/gfe_test/mark.scad`
- `/tmp/stl/mark3.stl`
- `modules/module_gridfinity_cup.scad`

_Importance: 6 · Confidence: 1_
