---
type: file_edit
title: Patched gridfinity-scoop-port.md with orientation proof and measurement caveats
description: skill_manage patch on openscad-cad skill
resource: agentmemory://observation/obs_msswzz16_a85b6b0fe9b4
tags: ["OpenSCAD boolean difference orientation test", "marker cube boolean test", "facet count measurement artifact", "gridfinity scoop port", "openscad-cad", "file_edit"]
timestamp: 2026-08-14T12:19:54.518325+00:00
source: agentmemory
session_id: 20260814_064211_e73ee4
importance: 5
confidence: 1
---
# Summary

A skill_manage patch expanded the pitfalls section in references/gridfinity-scoop-port.md by prepending two diagnostic sections: an OpenSCAD marker-cube boolean test to conclusively prove scoop orientation (top vs bottom carving), and a caveat that total facet counts can cancel out when scoop and tab are both enabled, requiring scoop-region vertex measurement instead. The original seven pitfalls were retained. This documentation change captures hard-won debugging knowledge about the gridfinity scoop port placement math.

## Facts
- Replaced the "Pitfalls (do not repeat)" section in references/gridfinity-scoop-port.md with an expanded version
- Added "Definitive orientation proof — the marker-cube boolean test" section describing embedding marker cubes at known Z, subtracting the scoop, and counting surviving verts in Z-bands to prove bottom vs top carving
- Added "Combined-feature measurement caveat" warning that total facet count can equal tab-only count when both scoop and tab are enabled; measure scoop-region vertex band instead of whole-model facet total
- Retained original 7 pitfalls: -D scoop_percent=1 ignored, verbatim geometry at negative Z/Y, params after } { parser error, undefined cavity_floor_z, /tmp editing vs mounted original, wrong 2*cavity_height placement formula, and total facet count unreliability with tab enabled
- Patch applied to skill 'openscad-cad'; 1 replacement confirmed successful

## Concepts
- OpenSCAD boolean difference orientation test
- marker cube boolean test
- facet count measurement artifact
- gridfinity scoop port
- openscad-cad

## Files
- `references/gridfinity-scoop-port.md`

_Importance: 5 · Confidence: 1_
