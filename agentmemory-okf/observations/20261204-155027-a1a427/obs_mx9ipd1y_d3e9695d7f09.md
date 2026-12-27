---
type: discovery
title: Viewed dxf-vector-files skill documentation
description: skill_view returned capability details for DXF inspection and colorization
resource: agentmemory://observation/obs_mx9ipd1y_d3e9695d7f09
tags: ["DXF vector drawings", "ezdxf", "CAD colorization", "DXF-as-image detection", "batch rendering", "discovery"]
timestamp: 2026-12-04T21:50:39.190249+00:00
source: agentmemory
session_id: 20261204_155027_a1a427
importance: 4
confidence: 1
---
# Summary

The agent retrieved the dxf-vector-files skill documentation, which describes how to identify DXF files disguised as images, inspect entity structure with ezdxf, apply per-entity colorization, render previews with matplotlib/Agg, and save colorized variants non-destructively. This establishes the established pattern for CAD/DXF work in this environment.

## Facts
- Tool: skill_view with input name "dxf-vector-files"; status ok, duration 438ms
- Skill: dxf-vector-files v1.0.0 by hermes-curator, MIT license; tags: dxf, ezdxf, cad, vector, colorize, preview
- Related skills: openscad-printable, openscad-cad
- Uploaded DXF files may land in /Users/davec/.hermes/images/ under an image extension regardless of true type; detect via `file` and `head -c 2000 | strings` looking for SECTION/HEADER/ENTITIES or "AutoCAD Binary DXF"
- Workflow: survey with ezdxf.readfile and Counter of entity dxftypes; colorize per entity via e.rgb = (r,g,b) or e.dxf.color = rgb2int((r,g,b))
- Preview via ezdxf.addons.drawing (RenderContext + MatplotlibBackend) on matplotlib Agg backend headless; use dark background for near-white (ACI 25x) source colors; flatten splines for matplotlib
- Output rule: write non-destructive variants as <name>_colorized_<scheme>.dxf alongside the source; verify by re-reading the saved file

## Concepts
- DXF vector drawings
- ezdxf
- CAD colorization
- DXF-as-image detection
- batch rendering

## Files
- `/Users/davec/.hermes/images/`

_Importance: 4 · Confidence: 1_
