---
type: FileRead
title: Inspect libredwg entity structures
description: Examining dwg.h for circle, arc, ellipse, and base entity definitions
resource: agentmemory://observation/obs_mw9g8usy_eb578d587213
tags: ["C struct definitions", "DWG entity types", "libredwg", "geometric primitives", "fileread"]
timestamp: 2026-11-09T16:02:07.469207+00:00
source: agentmemory
session_id: local-1f28301d1d21594964207a1d5d9d73553a3bf4f15d6662387568057a6f54f82b
importance: 5
confidence: 1
---
# Summary

The user inspected the internal C structures of libredwg to understand the memory layout and fields for geometric entities like circles, arcs, and ellipses. This information is critical for correctly parsing or manipulating DWG entity data.

## Facts
- Dwg_Entity_ARC includes center (BITCODE_3BD), radius (BITCODE_BD), thickness, extrusion, and angles.
- Dwg_Entity_CIRCLE includes center, radius, thickness, and extrusion.
- Dwg_Entity_ELLIPSE includes center, sm_axis (major axis), extrusion, axis_ratio, and angles.
- Dwg_object_entity uses a union to store various entity types including ARC, CIRCLE, and ELLIPSE.

## Concepts
- C struct definitions
- DWG entity types
- libredwg
- geometric primitives

## Files
- `/opt/homebrew/opt/libredwg/include/dwg.h`

_Importance: 5 · Confidence: 1_
