---
type: CommandRun
title: libredwg POLYLINE_PFACE vertex chain diagnosis
description: Compiled and ran diag4.c against pairsrc/a.dwg to inspect pface entity structures
resource: agentmemory://observation/obs_mw9gvn8r_c4eefdd98a96
tags: ["libredwg", "DWG file parsing", "POLYLINE_PFACE entity", "next_entity linked list", "commandrun"]
timestamp: 2026-11-09T16:19:50.759099+00:00
source: agentmemory
session_id: local-1f28301d1d21594964207a1d5d9d73553a3bf4f15d6662387568057a6f54f82b
importance: 5
confidence: 1
---
# Summary

Built a diagnostic C program with libredwg to inspect how POLYLINE_PFACE entities store their vertex relationships. The output shows all five pface objects have a chain length of 2 via next_entity links, zero owned vertices, NULL vertex array, and a valid first_vertex pointing to fixed type 13. This clarifies the in-memory structure of pface entities for subsequent DWG processing work.

## Facts
- Created /tmp/dwgtest/diag4.c using libredwg headers and static library at /opt/homebrew/opt/libredwg
- Program iterates Dwg_Object entries of type DWG_TYPE_POLYLINE_PFACE, follows next_entity chain from first_vertex to SEQEND
- Found 5 PFACE polylines (handles 339, 387, 435, 483, 531), all with chain=2, num_owned=0, vertex=NULL
- first_vertex is non-NULL for all, first_fixed=13 (vertex entity type)
- Exit code 0, no errors; output confirms pface entities use linked next_entity chains rather than owned vertex arrays

## Concepts
- libredwg
- DWG file parsing
- POLYLINE_PFACE entity
- next_entity linked list

## Files
- `/tmp/dwgtest/diag4.c`
- `/tmp/dwgtest/diag4`
- `/opt/homebrew/opt/libredwg/include/dwg.h`
- `/opt/homebrew/opt/libredwg/lib/libredwg.a`
- `pairsrc/a.dwg`

_Importance: 5 · Confidence: 1_
