---
type: file_write
title: Wrote A/B OpenSCAD test script for lid tab style
description: Script patches gridfinity_sliding_lid.scad to compare base vs tab-only STL output
resource: agentmemory://observation/obs_mstft8u2_f2c16e8a4421
tags: ["OpenSCAD", "Gridfinity sliding lid", "A/B geometry comparison", "patch -p0 in-place editing", "STL vertex count / md5 diffing", "file_write"]
timestamp: 2026-08-14T21:06:33.334512+00:00
source: agentmemory
session_id: 20260814_154410_b679c8
importance: 4
confidence: 1
---
# Summary

A bash script was written to set up an A/B geometry comparison of the Gridfinity sliding lid tabs: it sequentially patches style_tab and scoop_percent values in gridfinity_sliding_lid.scad, renders each variant to STL with OpenSCAD, and compares vertex counts and md5 hashes. This is a debugging experiment to isolate the visual/geometric contribution of the scoop versus the tab style.

## Facts
- Wrote /tmp/tab_ab.sh (662 bytes) at resolved path /private/tmp/tab_ab.sh
- Script operates in /tmp/gfe_clean and patches gridfinity_sliding_lid.scad in place with patch -p0
- Case 1 (base): style_tab 4 -> 5, scoop_percent 0.5 -> 0; renders /tmp/tab_base.stl and counts "vertex" lines
- Case 2 (tab only): style_tab 5 -> 4 (scoop stays 0); renders /tmp/tab_only.stl and counts vertex lines
- Uses openscad -o with stderr suppressed (2>/dev/null), then md5 of both STLs for comparison
- Lint skipped: no linter for .sh files; dirs_created true

## Concepts
- OpenSCAD
- Gridfinity sliding lid
- A/B geometry comparison
- patch -p0 in-place editing
- STL vertex count / md5 diffing

## Files
- `/tmp/tab_ab.sh`
- `/tmp/gfe_clean/gridfinity_sliding_lid.scad`
- `/tmp/tab_base.stl`
- `/tmp/tab_only.stl`

_Importance: 4 · Confidence: 1_
