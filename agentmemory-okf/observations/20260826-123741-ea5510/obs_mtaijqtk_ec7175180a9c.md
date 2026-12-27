---
type: file_write
title: OpenSCAD threaded standoff with extended solid base
description: Created threaded_standoff.scad to block epoxy from entering standoff bore
resource: agentmemory://observation/obs_mtaijqtk_ec7175180a9c
tags: ["OpenSCAD", "3D modeling", "CSG (constructive solid geometry)", "STL import", "Threaded standoff", "file_write"]
timestamp: 2026-08-26T19:55:13.926063+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 5
confidence: 1
---
# Summary

A new OpenSCAD file was written defining a threaded standoff with an extended solid bottom block. The 12.7mm extension seals the bore to prevent epoxy ingress, while the original centered STL geometry is preserved and translated upward. The design unions the solid cylinder base with the imported standoff for a single printable part.

## Facts
- File written to /Users/davec/standoff_project/threaded_standoff.scad (1134 bytes)
- Bottom extension EXT = 12.7mm (1/2 inch) solid cylinder plugs the bore
- Original thread geometry: major 20.89mm, minor 16.76mm
- Original standoff imported from standoff_bottom_centered.stl and shifted up by EXT
- $fn = 72 cylinder resolution; BODY_H = 19.3mm
- Linting skipped: no linter available for .scad files; write verified

## Concepts
- OpenSCAD
- 3D modeling
- CSG (constructive solid geometry)
- STL import
- Threaded standoff

## Files
- `/Users/davec/standoff_project/threaded_standoff.scad`

_Importance: 5 · Confidence: 1_
