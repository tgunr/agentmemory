---
type: FileRead
title: ProjectApi.cpp: torus, emboss_svg, update_volume_from_def
description: Exploring Lua Project API in PS codebase
resource: agentmemory://observation/obs_mupoxl3l_54e8b1df2ae1
tags: ["Lua API", "Emboss", "TriangleMesh", "volume settings", "fileread"]
timestamp: 2026-10-01T15:30:12.365898+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 4
confidence: 1
---
# Summary

Inspected two regions of ProjectApi.cpp to understand Lua-facing APIs for torus generation, SVG embossing, and volume definition updates. update_volume_from_def maps translate/rotate/params from Lua table onto Domain::ModelVolume.

## Facts
- File: src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp
- its_make_torus wrapper converts degrees to radians for ra/ta params and delegates to Biz::Algorithms::TriangleMesh::its_make_torus
- emboss_svg reads SVG shape via Biz::Emboss::read_shape_from_file, creates SvgShapeProvider, and generates mesh with is_outside=true
- update_volume_from_def applies translate (x/y/z offset), rotate (degrees converted to radians), and params (volume_settings via set_param) from a sol::table def
- EmbossTextOpts struct holds font, text, depth, font_prop

## Concepts
- Lua API
- Emboss
- TriangleMesh
- volume settings

## Files
- `src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp`

_Importance: 4 · Confidence: 1_
