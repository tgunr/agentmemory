---
type: FileRead
title: Viewed dxf-vector-files skill documentation
description: ezdxf-based DXF inspect/recolor/transform workflow and LLM classification guide
resource: agentmemory://observation/obs_muvehanx_8240722df0b8
tags: ["DXF vector drawings", "ezdxf colorization", "ACI color", "SPLINE flattening", "LLM classification feature digest", "non-destructive CAD variants", "fileread"]
timestamp: 2026-10-05T15:24:13.209931+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 4
confidence: 1
---
# Summary

Viewed the dxf-vector-files skill, which documents an ezdxf-based workflow for inspecting, recoloring, transforming, and previewing DXF drawings, plus LLM-based classification via numeric feature digests. Key pitfalls include identifying DXF masquerading as images, flattening blocks before feature extraction, assigning colors before saving, and delivering non-destructive variants.

## Facts
- Skill "dxf-vector-files" v1.0.0 by hermes-curator; tags: dxf, ezdxf, cad, vector, colorize, preview
- Related skills: openscad-printable, openscad-cad
- Workflow: identify real file type first (file + head/strings); ASCII DXF shows SECTION/HEADER/ENTITIES, binary shows "AutoCAD Binary DXF"; never run PIL/OpenCV on DXF
- Survey structure with ezdxf: Counter entity types, closed-vs-open counts, extents, colors; monochrome drawings (e.g. ACI 250) only differentiable per-entity
- Colorize per entity with true color via ezdxf.colors.rgb2int, setting e.rgb or e.dxf.color; schemes: by size (plasma), by position (viridis), random pastels
- Preview raster: flatten splines with spline.flattening(distance, segments) or use ezdxf.addons.drawing (RenderContext + MatplotlibBackend); use dark background for light source colors
- Verify round-trip: re-read saved DXF and confirm per-entity colors differ; assign before save
- Deliver variants as <name>_colorized_<scheme>.dxf alongside source; non-destructive rule (slicer profiles/print queues reference originals); show previews inline, attach via MEDIA:
- LLM classification: reduce DXF locally to numeric feature digest with ezdxf, send in one chat-completions call as strict JSON; never paste raw DXF text
- Flatten blocks before computing features: use insert.explode() (entity method), not import ezdxf.explode inside a function (shadows the module)
- Full LLM classification details in references/llm-classification.md

## Concepts
- DXF vector drawings
- ezdxf colorization
- ACI color
- SPLINE flattening
- LLM classification feature digest
- non-destructive CAD variants

## Files
- `references/llm-classification.md`

_Importance: 4 · Confidence: 1_
