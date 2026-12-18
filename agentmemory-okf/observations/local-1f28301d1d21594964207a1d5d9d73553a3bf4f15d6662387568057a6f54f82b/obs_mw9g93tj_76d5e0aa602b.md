---
type: CommandRun
title: Inspect libredwg header definitions
description: Examining polyline and vertex structures in dwg.h
resource: agentmemory://observation/obs_mw9g93tj_76d5e0aa602b
tags: ["DWG file format", "C structures", "polyline entity", "libredwg", "commandrun"]
timestamp: 2026-11-09T16:02:19.155043+00:00
source: agentmemory
session_id: local-1f28301d1d21594964207a1d5d9d73553a3bf4f15d6662387568057a6f54f82b
importance: 4
confidence: 1
---
# Summary

The user used sed and grep to inspect the internal structure of polyline entities and 2D vertices within the libredwg header file. This is likely to understand how vertex data and polyline properties are represented in the DWG format for implementation or debugging purposes.

## Facts
- COMMON_ENTITY_POLYLINE defines parent, has_vertex, num_owned, first_vertex, last_vertex, vertex, and seqend.
- _dwg_entity_POLYLINE_2D includes COMMON_ENTITY_POLYLINE plus flag, curve_type, start_width, end_width, thickness, and elevation.
- _dwg_entity_VERTEX_2D structure starts with a parent pointer and a flag field.

## Concepts
- DWG file format
- C structures
- polyline entity
- libredwg

## Files
- `/opt/homebrew/opt/libredwg/include/dwg.h`

_Importance: 4 · Confidence: 1_
