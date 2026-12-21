---
type: discovery
title: ezdxf LWPOLYLINE virtual entity decomposition source retrieved
description: Inspected ezdxf.render.polyline virtual_lwpolyline_entities and _virtual_polyline_entities on remote panel render host
resource: agentmemory://observation/obs_mx9ivl65_eec331cd167a
tags: ["ezdxf", "LWPOLYLINE", "virtual entities", "bulge_to_arc", "OCS to WCS transformation", "DXF rendering", "panel audit verification", "discovery"]
timestamp: 2026-12-04T21:55:29.645032+00:00
source: agentmemory
session_id: 20261204_155027_a1a427
importance: 5
confidence: 1
---
# Summary

Retrieved the ezdxf source for virtual LWPOLYLINE decomposition as part of the panel audit verification setup. The code shows polyline segments become virtual LINE entities for straight segments (WCS-transformed via OCS) and ARC entities for bulged segments (angles in degrees), with closed polylines appending the first point. These yielded entities have no handles and are not database-resident, which matters for any downstream rendering or auditing logic that iterates panel geometry.

## Facts
- Command ran over SSH to root@10.1.2.1 using PYTHONPATH=/tmp/hermes-verify-panel-audit-deps and /opt/panelrender-venv/bin/python, exit_code 0, duration 900ms
- virtual_lwpolyline_entities(lwpolyline) yields 'virtual' LINE or ARC entities at original positions; entities are not stored in the entity database, have no handle, and are assigned to no layout (internal API)
- Asserts dxftype() == "LWPOLYLINE"; reads points via lwpolyline.get_points("xyb"); returns early if fewer than 2 points
- If lwpolyline.closed is truthy, the first point is appended to close the loop
- Delegates to _virtual_polyline_entities with elevation=lwpolyline.dxf.elevation, extrusion=lwpolyline.dxf.get("extrusion", None), dxfattribs=lwpolyline.graphic_properties(), and doc=lwpolyline.doc
- _virtual_polyline_entities uses OCS(extrusion) when extrusion is set, else OCS(), and tracks prev_point/prev_bulge while iterating (x, y, bulge) tuples
- When prev_bulge != 0.0, calls bulge_to_arc(prev_point, point, prev_bulge); if radius > 0 it yields an ARC with center Vec3(center.x, center.y, elevation), radius, start_angle/end_angle converted via math.degrees, and extrusion only if provided
- When prev_bulge == 0.0 it yields a LINE with start/end converted through ocs.to_wcs for both previous and current points
- Each segment copies dxfattribs into attribs, and entities are created with factory.new(dxftype=..., dxfattribs=attribs, doc=doc)

## Concepts
- ezdxf
- LWPOLYLINE
- virtual entities
- bulge_to_arc
- OCS to WCS transformation
- DXF rendering
- panel audit verification

## Files
- `ezdxf/render/polyline.py`
- `/tmp/hermes-verify-panel-audit-deps`

_Importance: 5 · Confidence: 1_
