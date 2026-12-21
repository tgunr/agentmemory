---
type: CommandRun
title: Parsed STL bounding boxes for cup vs lid geometry
description: Python regex parse of STL vertex data to compute robust bounding boxes
resource: agentmemory://observation/obs_mssyd431_e9cdbaa17cb0
tags: ["STL bounding box extraction", "OpenSCAD export verification", "regex parsing of mesh vertex data", "GridFinity cup and lid geometry", "网格几何体尺寸校验", "commandrun"]
timestamp: 2026-08-14T12:58:07.210804+00:00
source: agentmemory
session_id: 20260814_074410_c9b83a
importance: 4
confidence: 1
---
# Summary

A Python one-liner parsed STL vertex data to compute bounding boxes and vertex counts for three exported OpenSCAD meshes, since OpenSCAD lacks a built-in bbox reporting flag. Results show the cup variants (with and without flag) are geometrically identical at 15792 vertices spanning roughly 83.5 x 41.4 x 24.7 mm, while the lid-only mesh is 2076 vertices and 5.6 mm tall. This confirms the lid/cup split export works and that the flag parameter does not affect the exported geometry.

## Facts
- Ran a heredoc Python script using regex on `vertex X Y Z` lines to compute min/max XYZ and vertex counts for STL files
- /tmp/cup_noflag.stl: verts=15792, min=[-41.7, -20.7, 0.0], max=[41.8, 20.7, 24.7]
- /tmp/lidonly.stl: verts=2076, min=[-41.7, -20.7, 0.0], max=[41.7, 20.2, 5.6]
- /tmp/cuponly.stl: verts=15792, min=[-41.7, -20.7, 0.0], max=[41.8, 20.7, 24.7] — identical to cup_noflag.stl
- cup_noflag.stl and cuponly.stl produce byte-identical bounding boxes and vertex counts, suggesting the flag/non-flag cup variants are geometrically identical
- Note: OpenSCAD has no `--info` flag; STL parsing is the workaround for bbox extraction
- Command exited with exit_code 0

## Concepts
- STL bounding box extraction
- OpenSCAD export verification
- regex parsing of mesh vertex data
- GridFinity cup and lid geometry
- 网格几何体尺寸校验

## Files
- `/tmp/cup_noflag.stl`
- `/tmp/lidonly.stl`
- `/tmp/cuponly.stl`
- `/Volumes/projects/GridFinity/gridfinity_extended_openscad`

_Importance: 4 · Confidence: 1_
