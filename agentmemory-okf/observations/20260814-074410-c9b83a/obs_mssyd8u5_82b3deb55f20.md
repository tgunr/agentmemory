---
type: CommandRun
title: Verify cup-only render succeeds with textmetrics; no geometry change
description: OpenSCAD 2026.06.12; cup render with --enable textmetrics produces same vertex count as without
resource: agentmemory://observation/obs_mssyd8u5_82b3deb55f20
tags: ["OpenSCAD CLI rendering", "textmetrics flag", "render_choice parameter", "STL facet/vertex counting", "gridfinity_cup module", "sliding lid parametric model", "commandrun"]
timestamp: 2026-08-14T12:58:13.369655+00:00
source: agentmemory
session_id: 20260814_074410_c9b83a
importance: 5
confidence: 1
---
# Summary

Ran an OpenSCAD cup-only build (render_choice switched from "lid" to "cup" via sed) both with --enable textmetrics and without, confirming clean NoError output with 2632 vertices / 5264 facets and identical STL vertex counts (15792 both). This proves the cup body compiles standalone and that the textmetrics flag does not alter cup geometry, narrowing the textmetrics-related failure to the lid render path.

## Facts
- OpenSCAD version is 2026.06.12.
- sed replaced render_choice = "lid"; with render_choice = "cup"; in gridfinity_sliding_lid.scad.
- Command: openscad --enable textmetrics -o /tmp/cup_flag.stl gridfinity_sliding_lid.scad -- returns Status: NoError, Vertices 2632, Facets 5264.
- Grep for "Facets|Vertices|NoError|undefined|assert" showed no undefined-module or assertion errors, so the cup body module compiles standalone inside gridfinity_cup.
- Vertex-count comparison via regex counting "vertex" occurrences: cup_flag = 15792, cup_noflag = 15792 (15792 = 5264 facets x 3), i.e. the textmetrics flag changes nothing for the cup-only build.
- Conclusion implied: textmetrics only affects base/cup text metrics, not lid geometry; the earlier textmetrics error must be isolated to the lid path.

## Concepts
- OpenSCAD CLI rendering
- textmetrics flag
- render_choice parameter
- STL facet/vertex counting
- gridfinity_cup module
- sliding lid parametric model

## Files
- `/Volumes/projects/GridFinity/gridfinity_extended_openscad/gridfinity_sliding_lid.scad`
- `/tmp/cup_flag.stl`
- `/tmp/cup_noflag.stl`

_Importance: 5 · Confidence: 1_
