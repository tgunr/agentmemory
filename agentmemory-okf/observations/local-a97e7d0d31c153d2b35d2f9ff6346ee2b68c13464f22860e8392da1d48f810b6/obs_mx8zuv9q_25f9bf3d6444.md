---
type: FileRead
title: Viewed dxf-vector-files skill documentation
description: CAD drawing colorization and DXF-as-image detection skill
resource: agentmemory://observation/obs_mx8zuv9q_25f9bf3d6444
tags: ["DXF vector files", "ezdxf colorization", "CAD drawing preview", "DXF-as-image detection", "non-destructive CAD variants", "fileread"]
timestamp: 2026-12-04T13:03:03.374542+00:00
source: agentmemory
session_id: local-a97e7d0d31c153d2b35d2f9ff6346ee2b68c13464f22860e8392da1d48f810b6
importance: 4
confidence: 1
---
# Summary

Read the full skill documentation for DXF vector file handling. Covers identifying DXFs disguised as images, surveying structure, per-entity colorization schemes, raster preview rendering, round-trip verification, and non-destructive variant delivery. Includes a batch-rendering workflow for generating web thumbnails from a library of drawings.

## Facts
- Skill "dxf-vector-files" version 1.0.0 by hermes-curator, MIT license
- Tags: dxf, ezdxf, cad, vector, colorize, preview; related skills: openscad-printable, openscad-cad
- Workflow: identify real file type via `file` and `head` before image tools; never run PIL/OpenCV on DXF
- Survey structure with ezdxf: entity type counts, closed-vs-open, extents, current colors; monochrome drawings need per-entity differentiation
- Colorize per entity using ezdxf.colors.rgb2int; schemes: by size (plasma), by position (viridis), random palette (seeded pastels)
- Preview via ezdxf.addons.drawing (RenderContext + MatplotlibBackend) on Agg backend; flatten SPLINEs first; use dark background for light source colors
- Verify round-trip: re-read saved DXF and confirm per-entity colors differ before re-rendering
- Deliver variants only: write <name>_colorized_<scheme>.dxf alongside source; non-destructive rule for CAD/STL work
- Batch-rendering section: turn folder of DXF/SVG/raster designs into gallery previews against single source of truth

## Concepts
- DXF vector files
- ezdxf colorization
- CAD drawing preview
- DXF-as-image detection
- non-destructive CAD variants

## Files
- `skill:dxf-vector-files`

_Importance: 4 · Confidence: 1_
