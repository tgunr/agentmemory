---
type: FileRead
title: Read compartment tab logic in gridfinity cup module
description: Read lines 1624-1633 of module_gridfinity_cup.scad
resource: agentmemory://observation/obs_msswswo8_2f33f95fd474
tags: ["OpenSCAD", "GridFinity", "parametric compartment tab", "fileread"]
timestamp: 2026-08-14T12:14:24.862851+00:00
source: agentmemory
session_id: 20260814_064211_e73ee4
importance: 3
confidence: 1
---
# Summary

The agent read a section of the OpenSCAD module_gridfinity_cup.scad file containing conditional logic for rendering compartment tabs. Lines 1624-1633 show tab generation gated by style_tab and place_tab_top_left_only, computing tab width and angle before invoking _compartment_tab. This reveals how GridFinity Extended handles different tab styles for cup modules.

## Facts
- Read lines 1624-1633 (offset 1624, limit 12) of /Volumes/projects/GridFinity/gridfinity_extended_openscad/modules/module_gridfinity_cup.scad
- File has 1633 total lines and is 73437 bytes
- has_tab = style_tab != 5 and not place_tab_top_left_only
- tab_width = max(inner_width, inner_depth) when style_tab == 0, otherwise TAB_WIDTH_NOMINAL
- tab_angle is computed via get_tab_angle(style_tab)
- Calls _compartment_tab([inner_width, inner_depth], tab_width, tab_angle)

## Concepts
- OpenSCAD
- GridFinity
- parametric compartment tab

## Files
- `/Volumes/projects/GridFinity/gridfinity_extended_openscad/modules/module_gridfinity_cup.scad`

_Importance: 3 · Confidence: 1_
