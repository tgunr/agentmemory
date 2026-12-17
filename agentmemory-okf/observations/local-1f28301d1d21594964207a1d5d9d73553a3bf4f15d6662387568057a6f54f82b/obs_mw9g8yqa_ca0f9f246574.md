---
type: discovery
title: Inspect libredwg entity and modelspace definitions
description: Examining dwg.h for POLYLINE_2D structure and modelspace helpers
resource: agentmemory://observation/obs_mw9g8yqa_ca0f9f246574
tags: ["DWG entity structure", "libredwg", "modelspace", "bitcode flags", "POLYLINE_2D", "discovery"]
timestamp: 2026-11-09T16:02:12.558650+00:00
source: agentmemory
session_id: local-1f28301d1d21594964207a1d5d9d73553a3bf4f15d6662387568057a6f54f82b
importance: 5
confidence: 1
---
# Summary

The user used grep and sed to inspect the libredwg header file. This revealed the internal structure of the 2D polyline entity and how the library handles modelspace objects and bitcode flags.

## Facts
- Dwg_Entity_POLYLINE_2D contains bitcode fields for flags (closed, curve_fit, spline_fit, etc.), curve_type, width, thickness, elevation, and extrusion.
- Modelspace is identified by BITCODE_H BLOCK_RECORD_MSPACE (code 5) or by checking if an object has ownerhandle 2.
- Functions dwg_model_space_ref and dwg_model_space_object are available to access modelspace data.
- The library contains a wide variety of entity types including LWPOLYLINE, MESH, and SPLINE.

## Concepts
- DWG entity structure
- libredwg
- modelspace
- bitcode flags
- POLYLINE_2D

## Files
- `/opt/homebrew/opt/libredwg/include/dwg.h`

_Importance: 5 · Confidence: 1_
