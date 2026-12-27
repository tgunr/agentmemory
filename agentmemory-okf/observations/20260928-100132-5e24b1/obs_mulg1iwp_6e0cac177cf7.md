---
type: FileRead
title: Viewed dxf-vector-files skill
description: CAD/DXF colorization and classification workflow using ezdxf
resource: agentmemory://observation/obs_mulg1iwp_6e0cac177cf7
tags: ["ezdxf", "DXF colorization", "CAD vector workflow", "LLM classification digest", "fileread"]
timestamp: 2026-09-28T16:10:14.903781+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 4
confidence: 1
---
# Summary

Retrieved the full dxf-vector-files skill content, which documents ezdxf-based DXF inspection, per-entity colorization schemes, raster previewing, round-trip verification, non-destructive variant delivery, and LLM-based drawing classification via numeric digests.

## Facts
- Skill: dxf-vector-files v1.0.0 by hermes-curator; tags dxf, ezdxf, cad, vector, colorize, preview; related skills openscad-printable, openscad-cad.
- Workflow: identify true file type (ASCII/binary DXF markers) before image tools; survey entity types, closed-vs-open counts, extents, colors; colorize per entity via rgb2int true color; preview raster with dark background for light source colors; verify round-trip on saved file; deliver non-destructive variants named <name>_colorized_<scheme>.dxf.
- LLM classification uses a numeric feature digest in one chat-completions call, never raw DXF text; flatten blocks via insert.explode() before computing features.
- Reference details: references/llm-classification.md.

## Concepts
- ezdxf
- DXF colorization
- CAD vector workflow
- LLM classification digest

## Files
- `references/llm-classification.md`

_Importance: 4 · Confidence: 1_
