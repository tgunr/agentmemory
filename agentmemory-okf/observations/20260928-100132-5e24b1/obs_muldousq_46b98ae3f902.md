---
type: CommandRun
title: ezdxf script errors on DXF attribute access
description: Python script reading a DXF file fails when calling .keys() on a SPLINE entity's dxf namespace
resource: agentmemory://observation/obs_muldousq_46b98ae3f902
tags: ["ezdxf", "DXF file parsing", "SPLINE entity", "DXF attributes", "commandrun"]
timestamp: 2026-09-28T15:04:24.549019+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 3
confidence: 1
---
# Summary

A Python exploration script using ezdxf opened a DXF file and printed summary info for the first few entities. It successfully identified 96 total entities and inspected the first SPLINE's attributes, but failed when trying to call .keys() on the entity's dxf namespace, which does not support that method. This highlights that ezdxf DXF attribute objects are not standard dicts and lack a keys() method.

## Facts
- Command used python3 with ezdxf to read file at /Users/davec/Library/Application Support/Hermes/composer-images/1_62765c.png
- Total entities in modelspace: 96
- First entity (index 0) is a SPLINE with attributes: color=250, degree=3, flags=27, handle=70, layer=Layer 2, lineweight=9, owner=1F, control_point_tolerance=1e-10, knot_tolerance=1e-09
- Script crashed with ezdxf.lldxf.const.DXFAttributeError: Invalid DXF attribute "keys" for entity SPLINE
- Error occurred at line 23 attempting to call d.keys() on the SPLINE entity's dxf attribute object

## Concepts
- ezdxf
- DXF file parsing
- SPLINE entity
- DXF attributes

## Files
- `/Users/davec/Library/Application Support/Hermes/composer-images/1_62765c.png`

_Importance: 3 · Confidence: 1_
