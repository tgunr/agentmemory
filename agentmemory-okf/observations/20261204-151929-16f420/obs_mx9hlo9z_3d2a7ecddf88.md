---
type: FileRead
title: Loaded dxf-vector-files skill: ezdxf colorization workflow
description: Skill view via post-tool hook; duration 178ms, status ok
resource: agentmemory://observation/obs_mx9hlo9z_3d2a7ecddf88
tags: ["DXF", "ezdxf", "CAD vector drawings", "per-entity true color", "SPLINE flattening", "MatplotlibBackend rendering", "non-destructive file variants", "skill_view / skill library", "fileread"]
timestamp: 2026-12-04T21:19:47.495438+00:00
source: agentmemory
session_id: 20261204_151929_16f420
importance: 5
confidence: 1
---
# Summary

The agent viewed the "dxf-vector-files" skill, which documents a complete ezdxf-based workflow for inspecting and colorizing DXF CAD drawings. Key guidance: detect DXF files masquerading as images before using image tools, survey entities, assign per-entity true RGB colors under size/position/random schemes, render previews with flattened SPLINEs or ezdxf's drawing addon, verify by re-reading the saved file, and always output new variant files rather than overwriting originals. The skill hit its output truncation limit mid-way through the batch thumbnail-rendering section.

## Facts
- Skill name: dxf-vector-files, version 1.0.0, author hermes-curator, license MIT
- Description: Colorize DXF drawings with ezdxf; detect DXF-as-image.
- Tags: dxf, ezdxf, cad, vector, colorize, preview; related skills: openscad-printable, openscad-cad
- Chat uploads land in /Users/davec/.hermes/images/ under an image extension regardless of true file type — verify with `file` and `head -c 2000 | strings` (ASCII markers SECTION/HEADER/ENTITIES, or "AutoCAD Binary DXF").
- Never run PIL/OpenCV on a DXF; it is a vector database, not pixels.
- Survey structure with ezdxf: Counter(e.dxftype() for e in msp.query('SELECT_ALL')), closed SPLINEs via s.closed, extents and current colors; monochrome drawings (e.g. ACI 250 near-white) can only be differentiated per-entity.
- Per-entity true color: `from ezdxf.colors import rgb2int`; set e.rgb = (r,g,b) or e.dxf.color = rgb2int(...). Schemes: by size (flattened area → plasma colormap), by position (centroid gradient → viridis), random seeded pastel palette; one DXF per scheme.
- SPLINE cannot be stroked directly by matplotlib — flatten with spline.flattening(distance, segments) and draw as patches, or render with ezdxf.addons.drawing (RenderContext + MatplotlibBackend).
- Render on dark background when source colors are light (near-white ACI 25x on white preview looks empty).
- Verify round-trip: re-read saved DXF to confirm per-entity colors differ, then re-render preview from saved file.
- Deliver variants named <name>_colorized_<scheme>.dxf alongside source — never overwrite original (slicer profiles/print queues reference original filenames); attach via MEDIA:.
- Batch thumbnail section: use matplotlib.use("Agg") before importing pyplot for headless DXF→PNG; compute modelspace bbox (content truncated after this point).

## Concepts
- DXF
- ezdxf
- CAD vector drawings
- per-entity true color
- SPLINE flattening
- MatplotlibBackend rendering
- non-destructive file variants
- skill_view / skill library

## Files
- `/Users/davec/.hermes/images/`

_Importance: 5 · Confidence: 1_
