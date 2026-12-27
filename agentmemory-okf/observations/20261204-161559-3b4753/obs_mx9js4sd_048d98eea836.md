---
type: CommandRun
title: Remote DXF panel audit script crashed on shapely LineString error
description: executed via SSH on pve.root using /opt/panelrender-venv/bin/python
resource: agentmemory://observation/obs_mx9js4sd_048d98eea836
tags: ["DXF parsing", "shapely geometry", "epsilon flattening", "remote SSH execution", "commandrun"]
timestamp: 2026-12-04T22:20:48.061753+00:00
source: agentmemory
session_id: 20261204_161559_3b4753
importance: 5
confidence: 1
---
# Summary

Python code ran over SSH on pve.root to audit DXF panel geometry. It printed flattening epsilon metrics and spline details for multiple DXF files before failing with a GEOSException when shapely tried to build a LineString from invalid/empty point data.

## Facts
- Tool: execute_code, task_id sa-0-5807cddf, duration 1.24s, status ok but process exited 1
- Libraries: ezdxf 1.4.5, shapely 2.2.0
- Max epsilon-to-flatten: ~4.78e-09 across Geometric and Art_Nouveau DXF files
- Files audited include Art_Nouveau/1149.dxf, Art_Nouveau/24.dxf, Baroque/1.dxf, and Geometric/1167,1169,1133,1144,1176,1139
- Crash: shapely.errors.GEOSException "point array must contain 0 or >1 elements" in linestring.py:81 during LineString creation

## Concepts
- DXF parsing
- shapely geometry
- epsilon flattening
- remote SSH execution

## Files
- `/tmp/hermes-verify-panel-audit-deps/shapely/geometry/linestring.py`

_Importance: 5 · Confidence: 1_
