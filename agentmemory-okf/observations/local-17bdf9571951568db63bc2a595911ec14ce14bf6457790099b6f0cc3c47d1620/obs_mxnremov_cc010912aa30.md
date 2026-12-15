---
type: file_edit
title: Refactor _path_from_entity to accept tolerance parameter
description: Updating DXF path flattening logic
resource: agentmemory://observation/obs_mxnremov_cc010912aa30
tags: ["ezdxf", "path flattening", "DXF entity processing", "polyline generation", "file_edit"]
timestamp: 2026-12-14T21:03:01.471696+00:00
source: agentmemory
session_id: local-17bdf9571951568db63bc2a595911ec14ce14bf6457790099b6f0cc3c47d1620
importance: 5
confidence: 1
---
# Summary

The `_path_from_entity` function was refactored to allow callers to specify the flattening tolerance instead of using a hardcoded value. This improves flexibility for different precision requirements when converting DXF entities to polylines.

## Facts
- Modified function signature of `_path_from_entity` to include a `tolerance: float` parameter.
- Replaced hardcoded adaptive tolerance `max(0.02, 1e-3)` with the new `tolerance` argument.
- The function uses `ezdxf.path.flattening` to convert DXF entities into 2D polylines.

## Concepts
- ezdxf
- path flattening
- DXF entity processing
- polyline generation

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_f54812bc/dxf_complexity.py`

_Importance: 5 · Confidence: 1_
