---
type: file_edit
title: Update tab notch logic in Gridfinity Cup module
description: Replacing style-based tab logic with scoop percentage condition
resource: agentmemory://observation/obs_mstfw7zs_1ded38fcb69a
tags: ["OpenSCAD", "Gridfinity", "parametric design", "geometry conditional logic", "file_edit"]
timestamp: 2026-08-14T21:08:52.211871+00:00
source: agentmemory
session_id: 20260814_154410_b679c8
importance: 5
confidence: 0.9
---
# Summary

The logic for generating the grab notch tab on the inner wall was updated. Instead of checking for specific tab styles, it now relies on whether a scoop percent is defined, linking tab presence to the scoop feature.

## Facts
- Changed conditional from 'style_tab != 5 && !place_tab_top_left_only' to 'scoop_percent > 0'
- Modified OpenSCAD module for Gridfinity cup geometry

## Concepts
- OpenSCAD
- Gridfinity
- parametric design
- geometry conditional logic

## Files
- `/tmp/gfe_clean/modules/module_gridfinity_cup.scad`

_Importance: 5 · Confidence: 0.9_
