---
type: CommandRun
title: Search for gridfinity_cup and lip references
description: Analyzing git revision 988f310 of gridfinity_sliding_lid.scad
resource: agentmemory://observation/obs_mssybril_433ca702f3e6
tags: ["OpenSCAD modules", "Conditional rendering", "Parameterization", "Gridfinity", "commandrun"]
timestamp: 2026-08-14T12:57:04.264848+00:00
source: agentmemory
session_id: 20260814_074410_c9b83a
importance: 4
confidence: 1
---
# Summary

Executed a grep command on a specific git revision to locate how the cup and lip components are integrated into the sliding lid. This identifies the control flow for rendering choices and the parameterization of the lip geometry.

## Facts
- The file uses module <modules/module_gridfinity_cup.scad> at line 12.
- render_choice variable controls whether to render "both", "lid", or "cup".
- gridfinity_cup is called at line 305 within a conditional block.
- Lip settings are managed via a LipSettings object/struct (lines 356-360).
- Various lip parameters exist: lip_style, lip_side_relief_trigger, lip_top_relief_height, and lip_top_notches.

## Concepts
- OpenSCAD modules
- Conditional rendering
- Parameterization
- Gridfinity

## Files
- `gridfinity_extended_openscad/gridfinity_sliding_lid.scad`

_Importance: 4 · Confidence: 1_
