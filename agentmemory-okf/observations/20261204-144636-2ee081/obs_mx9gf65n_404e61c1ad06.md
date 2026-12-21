---
type: subagent
title: Viewed dxf-vector-files skill definition
description: skill_view returned documentation for DXF colorization with ezdxf
resource: agentmemory://observation/obs_mx9gf65n_404e61c1ad06
tags: ["DXF vector drawings", "ezdxf", "CAD colorization", "matplotlib preview", "non-destructive file variants", "subagent"]
timestamp: 2026-12-04T20:46:44.459399+00:00
source: agentmemory
session_id: 20261204_144636_2ee081
importance: 3
confidence: 1
---
# Summary

The agent invoked skill_view on the dxf-vector-files skill, retrieving documentation for inspecting, recoloring, and transforming DXF vector drawings with ezdxf. The skill covers detecting DXF files disguised as images, per-entity colorization schemes, raster preview rendering, and non-destructive variant delivery for CAD/laser/CAM workflows.

## Facts
- Skill name: dxf-vector-files, version 1.0.0, author hermes-curator, license MIT
- Tags: dxf, ezdxf, cad, vector, colorize, preview; related skills: openscad-printable, openscad-cad
- DXF files may arrive with image extensions in /Users/davec/.hermes/images/; detect via file command and strings for SECTION/HEADER/ENTITIES markers
- Never run PIL/OpenCV on DXF; it is a vector database, not pixels
- Colorize per entity using e.rgb = (r, g, b) or e.dxf.color = rgb2int((r,g,b)) from ezdxf.colors
- Preview via ezdxf.addons.drawing (RenderContext + MatplotlibBackend) on matplotlib Agg backend for headless rendering
- Save colorized outputs non-destructively as <name>_colorized_<scheme>.dxf alongside the source

## Concepts
- DXF vector drawings
- ezdxf
- CAD colorization
- matplotlib preview
- non-destructive file variants

_Importance: 3 · Confidence: 1_
