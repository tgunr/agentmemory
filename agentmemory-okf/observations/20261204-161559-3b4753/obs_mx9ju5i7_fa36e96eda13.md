---
type: CommandRun
title: Tested ezdxf open splines for duplicate/closed endpoints
description: Remote diagnostic via SSH to pve.root using /opt/panelrender-venv/bin/python
resource: agentmemory://observation/obs_mx9ju5i7_fa36e96eda13
tags: ["ezdxf splines", "open spline repeated endpoints", "DXF spline flattening", "Shapely LineString.is_simple", "duplicate vertex detection", "SSH remote execution", "panelrender Python venv", "commandrun"]
timestamp: 2026-12-04T22:22:22.303898+00:00
source: agentmemory
session_id: 20261204_161559_3b4753
importance: 3
confidence: 1
---
# Summary

The remote diagnostic checked whether repeated endpoints or a repeated middle vertex in ezdxf open splines create duplicate or self-intersecting flattened polylines. All sampled cases were simple and duplicate-free, though fitspline had more flattened points and a tiny nonzero endpoint separation.

## Facts
- Executed a Python script remotely over SSH to pve.root with /opt/panelrender-venv/bin/python, importing ezdxf and shapely.geometry.LineString.
- Tested five degree-3 spline cases: oldclosed and repeatend/threeend/repeatmiddle open splines with repeated (2,2) endpoints or repeated (3,2) middle, plus fitspline via add_spline with control points [(2,2),(3,2),(3,3),(2,3),(2,2)].
- Flattening used distance=0.00014 and segments=4; the script counted consecutive duplicate points (a==b), near points at 1e-12, LineString.is_simple, start-end distance, and last 10 coordinates.
- All cases had dup=0 and near=0, is_simple=True, and start-end distance 0.0 or 6.661338147750939e-16; SSH command exited 0.
- Flattened point counts were oldclosed 103, repeatend 98, threeend 104, repeatmiddle 99, and fitspline 213.

## Concepts
- ezdxf splines
- open spline repeated endpoints
- DXF spline flattening
- Shapely LineString.is_simple
- duplicate vertex detection
- SSH remote execution
- panelrender Python venv

_Importance: 3 · Confidence: 1_
