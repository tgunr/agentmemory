---
type: discovery
title: Loaded dxf-vector-files skill for DXF colorization with ezdxf
description: Skill doc v1.0.0 (hermes-curator, MIT) for inspecting, recoloring, and rendering DXF CAD drawings
resource: agentmemory://observation/obs_mx99l4uv_9050ba21ca2f
tags: ["dxf", "ezdxf", "CAD vector drawings", "DXF colorization", "ezdxf.addons.drawing", "matplotlib Agg headless rendering", "ACI colors / true color RGB", "non-destructive variant files", "discovery"]
timestamp: 2026-12-04T17:35:25.399803+00:00
source: agentmemory
session_id: 20261204_113509_4beb45
importance: 3
confidence: 1
---
# Summary

The agent loaded the dxf-vector-files skill, which documents how to inspect, recolor, and transform DXF vector drawings with ezdxf. The workflow emphasizes detecting DXF masquerading as images, surveying entities, per-entity true-color assignment with round-trip verification, and non-destructive delivery of colorized variants. It also covers headless batch rendering to web thumbnails using the Agg backend.

## Facts
- Skill dxf-vector-files v1.0.0 by hermes-curator (MIT), tags: dxf, ezdxf, cad, vector, colorize, preview; related skills: openscad-printable, openscad-cad.
- Uploaded files with image extensions may actually be DXF (chat uploads land in /Users/davec/.hermes/images/ under an image extension regardless of true type); detect with `file <path>` plus `head -c 2000 <path> | strings` (ASCII DXF shows SECTION/HEADER/ENTITIES; binary DXF shows "AutoCAD Binary DXF"). Never run PIL/OpenCV on DXF — it is a vector database, not pixels.
- Survey first with ezdxf.readfile and Counter(e.dxftype() for e in msp.query('SELECT_ALL')); record entity types, closed vs open counts, extents, and current colors (monochrome drawings, e.g. all ACI 250, need per-entity differentiation).
- Colorize per entity with true color via from ezdxf.colors import rgb2int and e.rgb = (r, g, b) or e.dxf.color = rgb2int((r, g, b)); schemes: by size (plasma), by centroid position gradient (viridis), or seeded random pastels; generate one DXF per scheme.
- Preview with ezdxf.addons.drawing (RenderContext + MatplotlibBackend); flatten SPLINE entities via spline.flattening(distance, segments) before matplotlib stroking; use a dark background when source colors are light (near-white ACI 250 on white looks empty).
- Verify round-trip: re-read the saved DXF and confirm per-entity colors differ, then re-render from the saved file; assign colors before saving.
- Non-destructive rule: deliver <name>_colorized_<scheme>.dxf alongside the original, never overwrite it (slicer profiles/print queues reference original filenames); show previews inline and attach DXFs via MEDIA:.
- Batch-rendering: use ezdxf.addons.drawing on the Agg backend with matplotlib.use("Agg") before importing pyplot for headless output; compute the modelspace bbox to size images.

## Concepts
- dxf
- ezdxf
- CAD vector drawings
- DXF colorization
- ezdxf.addons.drawing
- matplotlib Agg headless rendering
- ACI colors / true color RGB
- non-destructive variant files

_Importance: 3 · Confidence: 1_
