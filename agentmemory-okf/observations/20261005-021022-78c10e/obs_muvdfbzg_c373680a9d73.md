---
type: discovery
title: dxf-vector-files skill: DXF colorization and LLM classification with ezdxf
description: Skill for inspecting, recoloring, transforming DXF drawings and detecting DXF-as-image uploads
resource: agentmemory://observation/obs_muvdfbzg_c373680a9d73
tags: ["DXF vector drawing manipulation", "ezdxf colorization", "per-entity true color", "DXF-as-image detection", "LLM classification via feature digest", "discovery"]
timestamp: 2026-10-05T14:54:42.022845+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 5
confidence: 1
---
# Summary

The dxf-vector-files skill provides a complete workflow for working with DXF drawings using ezdxf: identify file type, survey structure, colorize per entity, preview as raster, verify round-trip, and deliver non-destructive variants. It also covers LLM-based classification via numeric feature digests. Content was truncated during retrieval.

## Facts
- Skill name: dxf-vector-files, version 1.0.0, author hermes-curator, MIT license
- Tags: dxf, ezdxf, cad, vector, colorize, preview; related skills: openscad-printable, openscad-cad
- Identify real file type first: ASCII DXF shows SECTION/HEADER/ENTITIES markers, binary shows "AutoCAD Binary DXF"; never run PIL/OpenCV on DXF
- Survey structure with ezdxf: Counter of entity types, closed-vs-open counts, extents, colors; monochrome drawings differentiated per-entity
- Colorize per entity with true color via e.rgb = (r,g,b) or e.dxf.color = rgb2int((r,g,b)); schemes by size, position, random palette
- Preview: flatten SPLINE via spline.flattening(distance, segments) or use ezdxf.addons.drawing (RenderContext + MatplotlibBackend); dark background for light source colors
- Verify round-trip: re-read saved DXF, confirm per-entity colors differ, re-render preview from saved file
- Deliver variants not original: write name_colorized_scheme.dxf alongside source; non-destructive rule
- LLM classification: reduce DXF to numeric feature digest with ezdxf, send in one chat-completions call with strict JSON; flatten blocks via insert.explode() first
- Chat uploads land in /Users/davec/.hermes/images/ under image extension regardless of true type

## Concepts
- DXF vector drawing manipulation
- ezdxf colorization
- per-entity true color
- DXF-as-image detection
- LLM classification via feature digest

## Files
- `/Users/davec/.hermes/images/`

_Importance: 5 · Confidence: 1_
