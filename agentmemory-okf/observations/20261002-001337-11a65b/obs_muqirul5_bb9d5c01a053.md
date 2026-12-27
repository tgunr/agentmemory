---
type: CommandRun
title: probe0.py taxonomy summary output
description: Ran probe script in imgtagplus-fork project with .venv Python
resource: agentmemory://observation/obs_muqirul5_bb9d5c01a053
tags: ["Python probe script execution", "DXF taxonomy classification", "virtual environment", "commandrun"]
timestamp: 2026-10-02T05:25:33.206555+00:00
source: agentmemory
session_id: 20261002_001337_11a65b
importance: 4
confidence: 1
---
# Summary

Executed /tmp/probe0.py using the project's virtual environment Python in /Users/davec/Desktop/DXF/imgtagplus-fork. The script printed a taxonomy_summary() JSON structure defining classification axes for DXF processing, including process types, geometry kinds, and material families. Exit code 0 indicates successful execution; output was truncated by head -120.

## Facts
- Command: cd /Users/davec/Desktop/DXF/imgtagplus-fork && .venv/bin/python /tmp/probe0.py 2>&1 | head -120
- Exit code: 0, no error
- Output begins taxonomy_summary() JSON with axes: process, geometry_kind, material_family
- Process axis values: PROFILE_CUT, POCKET_MILL, ENGRAVE, ETCH, DRILL, MARK, INLAY, FIXTURE, STENCIL
- Geometry kind axis values: OPEN_CONTOUR, CLOSED_CONTOUR, FILLED_AREA, HATCH, POLYLINE_CHAIN, POINT_CLOUD, TEXT_BLOCK, MIXED
- Material family axis values: WOOD, PLYWOOD, MDF, ACRYLIC, PLASTIC, ALUMINUM, STEEL, BRASS (output truncated)

## Concepts
- Python probe script execution
- DXF taxonomy classification
- virtual environment

## Files
- `/tmp/probe0.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork`

_Importance: 4 · Confidence: 1_
