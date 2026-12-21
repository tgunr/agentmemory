---
type: CommandRun
title: Render script run dumps tab geometry parameters
description: bash /tmp/render_tab.sh succeeded (exit 0) and echoed CFTOP, TABGATE, TABRECT values
resource: agentmemory://observation/obs_mstfstpi_cea1ff3a1c0b
tags: ["render script", "geometry parameters", "tab geometry", "mesh vertex count", "parameter echo diagnostics", "commandrun"]
timestamp: 2026-08-14T21:06:13.728529+00:00
source: agentmemory
session_id: 20260814_154410_b679c8
importance: 4
confidence: 1
---
# Summary

The render script /tmp/render_tab.sh executed cleanly and produced a mesh of 19686 vertices while echoing the resolved parameters for three components: CFTOP, TABGATE, and TABRECT. These echoed values (status flags st/ptlo, spacing sp, and rectangle position/size fy, tz, th, tw) serve as verification of the computed tab geometry.

## Facts
- Command: bash /tmp/render_tab.sh, timeout 300s, exit_code 0
- Mesh/vertex count reported: verts=19686
- CFTOP: st = 4, ptlo = false, sp = 0.5
- TABGATE: st = 4, ptlo = false
- TABRECT: x = 61, fy = 38.475, tz = 9.5625, th = 5.725, tw = 20
- Output groups are separated by section banners (--- CFTOP ---, --- TABGATE ---, --- TABRECT ---)

## Concepts
- render script
- geometry parameters
- tab geometry
- mesh vertex count
- parameter echo diagnostics

## Files
- `/tmp/render_tab.sh`

_Importance: 4 · Confidence: 1_
