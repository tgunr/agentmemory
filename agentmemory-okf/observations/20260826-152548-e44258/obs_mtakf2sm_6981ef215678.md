---
type: file_write
title: OpenSCAD standoff with tactile orientation detents written
description: /Users/davec/standoff_project/threaded_standoff_with_indicator.scad
resource: agentmemory://observation/obs_mtakf2sm_6981ef215678
tags: ["OpenSCAD", "3D modeling", "tactile orientation indicators", "detent bumps", "CSG union", "threaded standoff", "file_write"]
timestamp: 2026-08-26T20:47:35.395537+00:00
source: agentmemory
session_id: 20260826_152548_e44258
importance: 5
confidence: 1
---
# Summary

An OpenSCAD file was created defining a threaded flanged standoff with a 12.7mm extended bottom to keep pooled epoxy below the threads, plus tactile orientation detent bumps spaced every 30 degrees on a cylindrical band above the flange. The smooth surface between bumps serves as the 0° reference flat. The design imports base_centered.stl, shifts it up by EXT, adds a solid bore-filling plug, and places the indicator band just above the flange.

## Facts
- File written: /Users/davec/standoff_project/threaded_standoff_with_indicator.scad
- 1939 bytes written, directories created, file verified
- Lint skipped: no linter for .scad files
- Extension EXT = 12.7mm (1/2 inch)
- Detent interval 30°, size 1.2mm, width 6mm, flat length 12mm
- Body radius BODY_R = 18.155mm
- Imports base_centered.stl as original_base module
- Geometry uses union of solid plug cylinder, translated original base, and indicator band

## Concepts
- OpenSCAD
- 3D modeling
- tactile orientation indicators
- detent bumps
- CSG union
- threaded standoff

## Files
- `/Users/davec/standoff_project/threaded_standoff_with_indicator.scad`

_Importance: 5 · Confidence: 1_
