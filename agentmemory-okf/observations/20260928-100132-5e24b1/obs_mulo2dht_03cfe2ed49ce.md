---
type: discovery
title: dxf-vector-files skill viewed: ezdxf DXF colorization workflow
description: Skill definition for inspecting, recoloring, and classifying DXF vector drawings
resource: agentmemory://observation/obs_mulo2dht_03cfe2ed49ce
tags: ["ezdxf DXF manipulation", "DXF colorization workflow", "CAD vector files", "DXF-as-image detection", "hermes skills", "discovery"]
timestamp: 2026-09-28T19:54:51.471794+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 4
confidence: 1
---
# Summary

The skill_view tool returned the full documentation for the dxf-vector-files skill, which covers identifying DXF files mislabeled as images, surveying DXF structure with ezdxf, per-entity colorization with true color (RGB), raster preview strategies, non-destructive variant delivery, and LLM-based part classification using a numeric feature digest instead of raw DXF text.

## Facts
- Skill name: dxf-vector-files, version 1.0.0, author hermes-curator, license MIT
- Tags: dxf, ezdxf, cad, vector, colorize, preview; related skills: openscad-printable, openscad-cad
- Uploaded images that are actually DXF land in /Users/davec/.hermes/images/ under image extensions regardless of true type
- Never run PIL/OpenCV on DXF — it is a vector database, not pixels; use `file` and `head -c 2000 | strings` to identify ASCII DXF (SECTION/HEADER/ENTITIES) or binary DXF (AutoCAD Binary DXF)
- ezdxf workflow: readfile, survey entity types via Counter, check closed vs open splines, record extents and current colors
- Colorize per entity with true color via ezdxf.colors.rgb2int and e.rgb = (r,g,b) or e.dxf.color = rgb2int((r,g,b))
- Color schemes: by size (closed outline area → colormap), by position (centroid gradient → colormap), random seeded pastel palette
- Preview via ezdxf.addons.drawing (RenderContext + MatplotlibBackend) or matplotlib with spline.flattening(); use dark background for light source colors
- Non-destructive delivery: write <name>_colorized_<scheme>.dxf alongside source; show previews inline, attach DXFs via MEDIA:
- LLM classification: reduce DXF to numeric feature digest with ezdxf, send in one chat-completions call for strict JSON; never paste raw DXF text
- Flatten blocks before computing features using insert.explode() (entity method, not ezdxf.explode import which shadows)

## Concepts
- ezdxf DXF manipulation
- DXF colorization workflow
- CAD vector files
- DXF-as-image detection
- hermes skills

## Files
- `/Users/davec/.hermes/images/`
- `references/llm-classification.md`

_Importance: 4 · Confidence: 1_
