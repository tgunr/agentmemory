---
type: CommandRun
title: OpenSCAD Gridfinity tab probe mesh bounds
description: Generated and inspected a single compartment tab STL at Z=30.8
resource: agentmemory://observation/obs_mssww5fm_cecd0f072bf5
tags: ["OpenSCAD", "Gridfinity", "compartment tab geometry", "STL mesh bounds", "Python STL parsing", "commandrun"]
timestamp: 2026-08-14T12:16:56.190152+00:00
source: agentmemory
session_id: 20260814_064211_e73ee4
importance: 3
confidence: 1
---
# Summary

A quick OpenSCAD probe isolated the Gridfinity compartment tab geometry and exported it as an STL. Parsing the mesh showed 20 triangles and Y extents of ±21.0, matching the 42 mm inner width.

## Facts
- Created /tmp/gfe_test/tabprobe.scad including modules/module_gridfinity_cup.scad.
- Set inner_width=42, inner_depth=42, cavity_height=30, floorht=0.8 and placed _compartment_tab([inner_width, inner_depth], TAB_WIDTH_NOMINAL, 90) at Z=floorht+cavity_height=30.8.
- Ran /opt/homebrew/bin/openscad to produce /tmp/stl/tabp.stl; output reported "Triangles: 20" and exited 0.
- Python STL vertex parse found tab solid Z26.1..32.8 and Y-21.0..21.0, confirming a 42 mm-wide tab centered on Y=0.

## Concepts
- OpenSCAD
- Gridfinity
- compartment tab geometry
- STL mesh bounds
- Python STL parsing

## Files
- `/tmp/gfe_test/tabprobe.scad`
- `/tmp/stl/tabp.stl`

_Importance: 3 · Confidence: 1_
