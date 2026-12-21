---
type: FileRead
title: Read compartment_features module in gridfinity cup module
description: Lines 1606-1625 of module_gridfinity_cup.scad showing scoop and tab logic
resource: agentmemory://observation/obs_msswslai_1dc0991f66cf
tags: ["OpenSCAD modules", "GridFinity", "compartment scoop geometry", "coordinate transform / mirror and translate", "cornercopy pattern", "scoop_percent parameter", "style_tab parameter", "fileread"]
timestamp: 2026-08-14T12:14:10.115423+00:00
source: agentmemory
session_id: 20260814_064211_e73ee4
importance: 4
confidence: 1
---
# Summary

Read the compartment_features module to understand how compartment scoops and tabs are generated. The scoop geometry from _compartment_scoop is transformed (translated up by cavity_floor_z + cavity_height and mirrored in Y) so its lower-half volume maps correctly onto the positive-Z cavity and the +Y front wall. Tab emission is gated on style_tab != 5 and place_tab_top_left_only being false.

## Facts
- File: /Volumes/projects/GridFinity/gridfinity_extended_openscad/modules/module_gridfinity_cup.scad, 1633 total lines, 73437 bytes
- module compartment_features(inner_width, inner_depth, cavity_height, cavity_floor_z = 0, scoop_percent = 0, style_tab = 5, place_tab_top_left_only = false)
- Scoop is emitted only when scoop_percent > 0 and cavity_height > 0
- _compartment_scoop computes scoop = scoop_percent * size_mm.z/2 and its solid occupies the lower half of size_mm.z (local Z from -size_mm.z to -size_mm.z/2)
- Cavity lives at positive Z: floor at z=cavity_floor_z rising cavity_height upward, centered at origin via cornercopy, with +Y as the front wall
- Scoop placement: translate([0,0, cavity_floor_z + cavity_height]) then mirror([0,1,0]) then _compartment_scoop([inner_width, inner_depth, cavity_height], scoop_percent) — passing size_mm.z = cavity_height maps the solid's lower half onto the cavity's bottom half and mirrors it to the +Y front wall
- has_tab = style_tab != 5 && (!place_tab_top_left_only); style_tab default 5 means no tab
- Read was truncated; next offset is 1626

## Concepts
- OpenSCAD modules
- GridFinity
- compartment scoop geometry
- coordinate transform / mirror and translate
- cornercopy pattern
- scoop_percent parameter
- style_tab parameter

## Files
- `/Volumes/projects/GridFinity/gridfinity_extended_openscad/modules/module_gridfinity_cup.scad`

_Importance: 4 · Confidence: 1_
