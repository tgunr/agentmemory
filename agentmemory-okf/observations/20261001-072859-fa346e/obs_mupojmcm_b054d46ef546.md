---
type: CommandRun
title: Computed 3MF model bounding box via Python XML parser
description: Parsed /tmp/mb3mf/3D/3dmodel.model to find vertex min/max extents
resource: agentmemory://observation/obs_mupojmcm_b054d46ef546
tags: ["3MF file format", "3D model bounding box", "XML parsing", "commandrun"]
timestamp: 2026-10-01T15:19:20.802653+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

A Python script parsed the 3MF XML model file, iterated all object/vertex elements, and computed the axis-aligned bounding box. The model measures 150×150×6.2 units, spanning X from -556.06 to -406.06, Y from 3.56 to 153.56, and Z from 0.0 to 6.2. This provides the geometric extent of the 3D model.

## Facts
- Working directory: /tmp/mb3mf
- File parsed: 3D/3dmodel.model using xml.etree.ElementTree with 3MF core namespace
- min bounds: [-556.06, 3.56, 0.0]
- max bounds: [-406.06, 153.56, 6.2]
- model size: [150.0, 150.0, 6.2]
- exit_code: 0, no errors

## Concepts
- 3MF file format
- 3D model bounding box
- XML parsing

## Files
- `/tmp/mb3mf/3D/3dmodel.model`

_Importance: 5 · Confidence: 1_
