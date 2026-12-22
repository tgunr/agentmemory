---
type: CommandRun
title: Inspected ezdxf Modelspace.add_spline signature
description: Ran in /tmp/lp5 using uv with ezdxf 1.4.5
resource: agentmemory://observation/obs_mxmbkknj_9b5634b8cd86
tags: ["ezdxf", "DXF spline creation", "Modelspace.add_spline", "Python introspection", "commandrun"]
timestamp: 2026-12-13T20:51:58.735448+00:00
source: agentmemory
session_id: local-3742de5e8a17b41556fa1a877822d9f8b06834433128627535a54e73659d701c
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to inspect the ezdxf library's Modelspace.add_spline method signature using Python introspection. This confirmed the API for adding splines to DXF modelspace, including optional fit points, degree defaulting to 3, and dxfattribs parameter.

## Facts
- ezdxf version is 1.4.5
- Modelspace.add_spline signature: (self, fit_points: Optional[Iterable[UVec]] = None, degree: int = 3, dxfattribs=None) -> Spline
- Command completed successfully with exit code 0

## Concepts
- ezdxf
- DXF spline creation
- Modelspace.add_spline
- Python introspection

## Files
- `/tmp/lp5`

_Importance: 4 · Confidence: 1_
