---
type: discovery
title: ezdxf virtual_entities source inspection for LWPolyline/Polyline
description: Remote inspect of ezdxf entity disassembly methods via SSH
resource: agentmemory://observation/obs_mx9ivbzr_848ac3d273b2
tags: ["ezdxf", "virtual_entities", "LWPOLYLINE disassembly", "POLYLINE disassembly", "DXF rendering", "SSH remote inspection", "discovery"]
timestamp: 2026-12-04T21:55:17.751088+00:00
source: agentmemory
session_id: 20261204_155027_a1a427
importance: 5
confidence: 1
---
# Summary

Inspected the ezdxf source on a remote host to confirm how LWPOLYLINE and POLYLINE entities are expanded into primitive LINE/ARC/3DFACE geometry. Both use a __virtual_entities__ protocol with set_source_of_copy, and the module-level disassemble.virtual_entities acts as a typed dispatcher. This informs how the panel renderer should flatten polylines for audit/rendering.

## Facts
- Command run via SSH: ssh root@10.1.2.1 with PYTHONPATH=/tmp/hermes-verify-panel-audit-deps and /opt/panelrender-venv/bin/python; exit_code 0, duration ~1.3s
- LWPolyline.virtual_entities yields virtual Line or Arc primitives via virtual_lwpolyline_entities(self), calling e.set_source_of_copy(self)
- Polyline.virtual_entities yields virtual Line, Arc, or Face3d via virtual_polyline_entities(self), also calling e.set_source_of_copy(self)
- Virtual entities are located at original location but not stored in entity database, have no handle, and are not assigned to any layout
- ezdxf.disassemble.virtual_entities(entity) dispatches to entity.__virtual_entities__() if isinstance(entity, SupportsVirtualEntities), else raises TypeError with message "does not support the __virtual_entities__ protocol"
- Depends on inspect.source of ezdxf entities; relevant to a panel render audit project

## Concepts
- ezdxf
- virtual_entities
- LWPOLYLINE disassembly
- POLYLINE disassembly
- DXF rendering
- SSH remote inspection

## Files
- `ezdxf/entities/lwpolyline.py`
- `ezdxf/entities/polyline.py`
- `ezdxf/disassemble.py`

_Importance: 5 · Confidence: 1_
