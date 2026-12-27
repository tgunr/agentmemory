---
type: Observation
title: Viewed dxf-vector-files skill definition
description: Skill for inspecting, recoloring, and classifying DXF drawings with ezdxf
resource: agentmemory://observation/obs_mun4ogww_22ee1f0dd331
tags: ["DXF vector drawings", "ezdxf", "CAD colorization", "LLM classification via feature digest", "observation"]
timestamp: 2026-09-29T20:27:42.364343+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 4
confidence: 1
---
# Summary

The agent retrieved the dxf-vector-files skill definition, which documents workflows for detecting DXF files disguised as images, surveying DXF entity structure, per-entity colorization with true color via ezdxf, raster previewing, non-destructive variant delivery, and LLM-based part classification using a numeric feature digest. This skill is referenced alongside OpenSCAD printable/CAD skills in the user's CAD/STL workflow.

## Facts
- Skill: dxf-vector-files v1.0.0 by hermes-curator, MIT license
- Tags: dxf, ezdxf, cad, vector, colorize, preview; related skills: openscad-printable, openscad-cad
- Uploaded "images" that are actually DXF land in /Users/davec/.hermes/images/ under an image extension
- Identify real DXF type via `file` and `head -c 2000 | strings` looking for SECTION/HEADER/ENTITIES or "AutoCAD Binary DXF"
- Colorize per entity with ezdxf: e.rgb = (r,g,b) or e.dxf.color = rgb2int((r,g,b))
- Preview via ezdxf.addons.drawing (RenderContext + MatplotlibBackend) or matplotlib with flattened splines; use dark background for light source colors
- Deliver non-destructive variants as <name>_colorized_<scheme>.dxf alongside the source
- LLM classification uses a numeric ezdxf feature digest in one strict-JSON chat-completions call; never paste raw DXF text
- Flatten blocks with insert.explode() before computing features; do not `import ezdxf.explode` inside a function (shadows)

## Concepts
- DXF vector drawings
- ezdxf
- CAD colorization
- LLM classification via feature digest

_Importance: 4 · Confidence: 1_
