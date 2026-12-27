---
type: discovery
title: Viewed dxf-vector-files skill for ezdxf DXF colorization
description: skill_view returned documentation for inspecting and recoloring DXF drawings
resource: agentmemory://observation/obs_muvchepc_9f3acaf5b4ed
tags: ["ezdxf", "DXF colorization", "CAD vector drawings", "non-destructive editing", "discovery"]
timestamp: 2026-10-05T14:28:19.244477+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 3
confidence: 1
---
# Summary

The agent retrieved the dxf-vector-files skill, which documents how to identify DXF files disguised as images, survey entity structure, colorize per entity with true color, render previews (preferring a dark background for light source colors), and deliver non-destructive colorized DXF variants. This matters because running PIL/OpenCV on a DXF is incorrect—it is a vector database, not pixels.

## Facts
- Skill name: dxf-vector-files, version 1.0.0, author hermes-curator, license MIT
- Description: Colorize DXF drawings with ezdxf; detect DXF-as-image.
- Tags: dxf, ezdxf, cad, vector, colorize, preview
- Related skills: openscad-printable, openscad-cad
- Uploaded "images" that are actually DXF land in /Users/davec/.hermes/images/ under an image extension
- Workflow uses ezdxf.readfile, modelspace entity queries, per-entity RGB color via ezdxf.colors.rgb2int, spline flattening, and MatplotlibBackend rendering
- Non-destructive rule: write <name>_colorized_<scheme>.dxf alongside the source; show previews inline and attach DXFs via MEDIA:

## Concepts
- ezdxf
- DXF colorization
- CAD vector drawings
- non-destructive editing

## Files
- `/Users/davec/.hermes/images/`

_Importance: 3 · Confidence: 1_
