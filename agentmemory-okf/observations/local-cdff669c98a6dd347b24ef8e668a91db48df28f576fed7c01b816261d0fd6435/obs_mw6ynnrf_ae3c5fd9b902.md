---
type: CommandRun
title: Compare DXF true-color and ACI fields
description: Inspected SPLINE and HATCH entities in two DXF files
resource: agentmemory://observation/obs_mw6ynnrf_ae3c5fd9b902
tags: ["DXF", "SPLINE", "HATCH", "true color 420", "ACI color 62", "commandrun"]
timestamp: 2026-11-07T22:14:12.743650+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 4
confidence: 1
---
# Summary

A Python comparison parsed paired DXF group codes and counted color-related fields. The colorized file contains many true-color SPLINE values and HATCH patterns, while the plain file uses only ACI color 250 and no HATCH patterns.

## Facts
- /Volumes/design/DXF/1001_colorized.dxf has 16 unique SPLINE group-420 true colors, each occurring 13 times
- In that file, SPLINE group-62 ACI color 250 occurs 204 times and HATCH group-2 occurs 194 times
- /Volumes/design/DXF/1.dxf has no SPLINE group-420 true colors
- In 1.dxf, SPLINE group-62 ACI color 250 occurs 96 times and HATCH group-2 occurs 0 times

## Concepts
- DXF
- SPLINE
- HATCH
- true color 420
- ACI color 62

## Files
- `/Volumes/design/DXF/1001_colorized.dxf`
- `/Volumes/design/DXF/1.dxf`

_Importance: 4 · Confidence: 1_
