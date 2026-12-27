---
type: CommandRun
title: Inspect SPLINE entities in 7.dxf
description: Parsed DXF group-code pairs and summarized all 186 splines
resource: agentmemory://observation/obs_mw6yn2p9_b51d8193f6f7
tags: ["DXF", "SPLINE", "group codes", "knot vector", "control points", "cubic spline", "commandrun"]
timestamp: 2026-11-07T22:13:45.448657+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 4
confidence: 1
---
# Summary

The diagnostic parsed the DXF in group-code/value pairs and found 186 cubic SPLINE entities on Layer 2, all with flag 11 and ACI color 250. Knot and control-point counts vary across the listed distributions, while 3D point coordinates appear 8376 times across codes 10, 20, and 30.

## Facts
- File inspected: /Volumes/design/DXF/7.dxf
- Found 186 SPLINE entities
- Every spline has group code 70 flag 11 and degree 3 (group code 71)
- Knot counts (group code 72): 12:38, 16:28, 20:4, 24:2, 32:3, 36:2, 40:3, 44:1, 52:7, 56:26, 60:44, 104:1, 108:3, 112:3, 116:8, 120:7, 124:2, 128:3, 132:1
- Control-point counts (group code 73): 8:38, 12:28, 16:4, 20:2, 28:3, 32:2, 36:3, 40:1, 48:7, 52:26, 56:44, 100:1, 104:3, 108:3, 112:8, 116:7, 120:2, 124:3, 128:1
- All splines use color 250 (group code 62) and layer "Layer 2" (group code 8)
- Group-code counts include 5:186, 8:186, 10:8376, 20:8376, 30:8376, 40:9120, 42:186, 43:186, 62:186, 70:186, 71:186, 72:186, 73:186, 74:186, 100:372, 210:186, 220:186, 230:186, 330:186, 370:186

## Concepts
- DXF
- SPLINE
- group codes
- knot vector
- control points
- cubic spline

## Files
- `/Volumes/design/DXF/7.dxf`

_Importance: 4 · Confidence: 1_
