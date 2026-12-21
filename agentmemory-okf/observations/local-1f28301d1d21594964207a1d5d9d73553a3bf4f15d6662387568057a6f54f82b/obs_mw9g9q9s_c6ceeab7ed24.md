---
type: FileRead
title: Inspected libredwg header for SPLINE, handle, and color structs
description: Grepped structs from /opt/homebrew/opt/libredwg/include/dwg.h
resource: agentmemory://observation/obs_mw9g9q9s_c6ceeab7ed24
tags: ["libredwg", "DWG file format", "SPLINE entity", "handle reference", "Dwg_Color structure", "truecolor and alpha", "DXF group codes", "fileread"]
timestamp: 2026-11-09T16:02:48.250534+00:00
source: agentmemory
session_id: local-1f28301d1d21594964207a1d5d9d73553a3bf4f15d6662387568057a6f54f82b
importance: 4
confidence: 1
---
# Summary

Read the libredwg public header to confirm exact field layouts of Dwg_SPLINE_control_point, Dwg_Handle, and Dwg_Color for parsing or emitting DWG data. These struct definitions and format macros are needed to correctly construct handle references, spline degree/control points, and color/alpha values.

## Facts
- Dwg_SPLINE_control_point has double fields x, y, z, w (lines 2879-2883).
- SPLINE enums: SPLINETYPE_QUADRATIC=5 (degree==2), SPLINETYPE_CUBIC=6 (default, degree==3); SPLINE_SCENARIO_SPLINE=1, SPLINE_SCENARIO_BEZIER=2.
- Dwg_Handle (line 1600) contains BITCODE_RC code (OFFSETOBJHANDLE if >6), BITCODE_RC size, BITCODE_HV value, BITCODE_B is_global.
- Handle format macros: FORMAT_H "%u.%u." FORMAT_HV, ARGS_H(hdl) expands code,size,value; FORMAT_REF includes absolute_ref.
- Dwg_Color_Method values: ACI=0xc2 (color index, default for entities), TRUECOLOR=0xc3, FGCOLOR=0xc5, NONE=0xc8.
- Dwg_Color (CmColor R15 and earlier) fields include BITCODE_BSd index (<0 off, 0 BYBLOCK, 256 BYLAYER), flag, raw, BITCODE_BL rgb (DXF 420), method, name/book_name (DXF 430), handle, alpha_raw, alpha_type (0 BYLAYER, 1 BYBLOCK, 3 alpha), alpha (DXF 440, 0-255).
- Typedefs: BITCODE_CMC = Dwg_Color, BITCODE_CMTC = truecolor even before r2004, BITCODE_ENC = Dwg_Color.

## Concepts
- libredwg
- DWG file format
- SPLINE entity
- handle reference
- Dwg_Color structure
- truecolor and alpha
- DXF group codes

## Files
- `/opt/homebrew/opt/libredwg/include/dwg.h`

_Importance: 4 · Confidence: 1_
