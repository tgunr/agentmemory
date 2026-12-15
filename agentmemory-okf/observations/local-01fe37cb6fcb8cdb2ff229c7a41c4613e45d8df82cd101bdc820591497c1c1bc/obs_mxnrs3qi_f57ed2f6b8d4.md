---
type: file_edit
title: Fix DXF coordinate mirroring in entity path flattening
description: Normalizing OCS extrusion to +Z to prevent artwork flipping
resource: agentmemory://observation/obs_mxnrs3qi_f57ed2f6b8d4
tags: ["DXF OCS (Object Coordinate System)", "WCS (World Coordinate System)", "extrusion vector normalization", "ezdxf", "file_edit"]
timestamp: 2026-12-14T21:13:30.090532+00:00
source: agentmemory
session_id: local-01fe37cb6fcb8cdb2ff229c7a41c4613e45d8df82cd101bdc820591497c1c1bc
importance: 6
confidence: 1
---
# Summary

The edit addresses a bug where DXF entities with a -Z extrusion would result in mirrored geometry when converted to paths. By forcing the extrusion vector to +Z via a cloned entity, the 2D shape is preserved without lossy 3D projection.

## Facts
- Added _to_wcs_2d helper function to normalize entity extrusion to (0, 0, 1).
- Prevents mirroring of X-coordinates when entities are extruded along -Z in the Object Coordinate System (OCS).
- Uses ezdxf to copy and modify entity attributes before path generation.

## Concepts
- DXF OCS (Object Coordinate System)
- WCS (World Coordinate System)
- extrusion vector normalization
- ezdxf

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_f54812bc/dxf_complexity.py`

_Importance: 6 · Confidence: 1_
