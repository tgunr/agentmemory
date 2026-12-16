---
type: discovery
title: Skill Discovery: dxf-vector-files
description: Capability overview for DXF manipulation and colorization
resource: agentmemory://observation/obs_mul8mvyu_42479eb76c3a
tags: ["ezdxf", "CAD vector manipulation", "DXF colorization", "spline flattening", "HATCH entities", "discovery"]
timestamp: 2026-09-28T12:42:54.676264+00:00
source: agentmemory
session_id: 20260928_065934_a495fd
importance: 5
confidence: 1
---
# Summary

The user queried the 'dxf-vector-files' skill to understand how to handle DXF files. The skill documentation provides a detailed workflow for identifying, surveying, colorizing, and previewing vector CAD drawings using Python and ezdxf.

## Facts
- Skill uses ezdxf for DXF manipulation (inspecting, recoloring, transforming).
- DXF files uploaded to /Users/davec/.hermes/images/ may be misidentified as images.
- Colorization strategies: By size (area), By position (centroid), or Random palette.
- Converting splines to raster requires flattening or using ezdxf.addons.drawing.
- Non-destructive rule: Always save variants (e.g., _colorized_scheme.dxf) instead of overwriting originals.
- Solid fills require HATCH entities; colorizing outlines does not automatically fill shapes.

## Concepts
- ezdxf
- CAD vector manipulation
- DXF colorization
- spline flattening
- HATCH entities

## Files
- `software-development/dxf-vector-files/SKILL.md`

_Importance: 5 · Confidence: 1_
