---
type: CommandRun
title: ezdxf polyline WCS conversion test via SSH
description: Remote execution on 10.1.2.1 verifying vertices_in_wcs and points_in_wcs
resource: agentmemory://observation/obs_mx9j0jki_cec9ff7a5420
tags: ["ezdxf", "vertices_in_wcs", "points_in_wcs", "LWPOLYLINE", "POLYLINE2D", "WCS coordinate conversion", "DXF polyline virtual entities", "commandrun"]
timestamp: 2026-12-04T21:59:20.850370+00:00
source: agentmemory
session_id: 20261204_155027_a1a427
importance: 5
confidence: 1
---
# Summary

A remote SSH command verified ezdxf's WCS coordinate conversion methods for DXF polyline entities. The test confirmed both LWPOLYLINE.vertices_in_wcs and POLYLINE2D.points_in_wcs exist and return correct world coordinates, and that a bulged LWPOLYLINE decomposes into ARC and LINE virtual entities.

## Facts
- Executed via ssh root@10.1.2.1 using /opt/panelrender-venv/bin/python with PYTHONPATH=/tmp/hermes-verify-panel-audit-deps
- Tested ezdxf LWPOLYLINE with format "xyseb" (4 points forming a square, close=True) and POLYLINE2D (2 points, close=True)
- Confirmed hasattr(a,"vertices_in_wcs") is True and hasattr(p,"points_in_wcs") is True
- virtual_entities() returned ['ARC', 'LINE', 'LINE', 'LINE'] for the bulged LWPOLYLINE
- vertices_in_wcs output: [(2.0,2.0,0.0), (4.0,2.0,0.0), (4.0,4.0,0.0), (2.0,4.0,0.0)]
- points_in_wcs output: [(0.0,0.0,0.0), (1.0,0.0,0.0)]
- Command completed with exit code 0 in 860ms; no error

## Concepts
- ezdxf
- vertices_in_wcs
- points_in_wcs
- LWPOLYLINE
- POLYLINE2D
- WCS coordinate conversion
- DXF polyline virtual entities

_Importance: 5 · Confidence: 1_
