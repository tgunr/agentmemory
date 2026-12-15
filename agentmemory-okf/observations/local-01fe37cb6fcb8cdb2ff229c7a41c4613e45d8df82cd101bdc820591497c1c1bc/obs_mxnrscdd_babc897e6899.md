---
type: file_edit
title: Improve curve detection in DXF complexity analysis
description: Updating dxf_complexity.py to detect flattened arcs/splines
resource: agentmemory://observation/obs_mxnrscdd_babc897e6899
tags: ["DXF complexity analysis", "curve detection heuristic", "geometry discretization", "ezdxf", "file_edit"]
timestamp: 2026-12-14T21:13:41.281639+00:00
source: agentmemory
session_id: local-01fe37cb6fcb8cdb2ff229c7a41c4613e45d8df82cd101bdc820591497c1c1bc
importance: 6
confidence: 1
---
# Summary

The code was updated to handle cases where DXF curves are discretized into many small linear segments. By analyzing segment distribution and span, the algorithm can now distinguish between true straight paths and flattened curves, providing more accurate complexity metrics.

## Facts
- The patch adds logic to detect curves that are represented as many short straight segments (flattened arcs/splines).
- It uses a heuristic where if 80% of segments are shorter than 1/32nd of the total span, the path is marked as curved.
- This change ensures machining time drivers (curves) are not misidentified as pure straight lines.
- The `_PathStats` return value now calculates `straight` as `total - curved`.

## Concepts
- DXF complexity analysis
- curve detection heuristic
- geometry discretization
- ezdxf

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_f54812bc/dxf_complexity.py`

_Importance: 6 · Confidence: 1_
