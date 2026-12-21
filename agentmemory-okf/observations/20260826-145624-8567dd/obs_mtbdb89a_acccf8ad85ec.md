---
type: CommandRun
title: OpenSCAD CLI failed due to unrecognized -c option
description: Attempted inline OpenSCAD code execution via terminal
resource: agentmemory://observation/obs_mtbdb89a_acccf8ad85ec
tags: ["OpenSCAD CLI", "STL export", "3D modeling", "commandrun"]
timestamp: 2026-08-27T10:16:24.712934+00:00
source: agentmemory
session_id: 20260826_145624_8567dd
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to generate an STL file from inline OpenSCAD code using the -c flag, but OpenSCAD does not support inline code execution via -c. The command failed and only printed the CLI usage information, meaning no STL file was produced. This reveals that OpenSCAD requires an actual .scad source file for headless export.

## Facts
- Command: timeout 10 openscad -o /tmp/simple_test.stl -c 'cylinder(h=10, r=25, center=false);'
- OpenSCAD returned 'unrecognised option -c'' and printed usage/help instead of executing
- OpenSCAD requires a .scad file as input; no -c flag exists for inline code
- Target output file /tmp/simple_test.stl was not created
- Supported OpenSCAD export formats include stl, off, wrl, amf, 3mf, csg, dxf, svg, pdf, png

## Concepts
- OpenSCAD CLI
- STL export
- 3D modeling

## Files
- `/tmp/simple_test.stl`

_Importance: 3 · Confidence: 1_
