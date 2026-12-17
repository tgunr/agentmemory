---
type: discovery
title: Skill Discovery: dxf-vector-files
description: Reviewing capabilities for DXF manipulation and colorization
resource: agentmemory://observation/obs_mxmbd6cq_6ad56be176ca
tags: ["ezdxf", "DXF colorization", "vector graphics processing", "headless rendering", "CAD workflows", "discovery"]
timestamp: 2026-12-13T20:46:13.610714+00:00
source: agentmemory
session_id: local-3742de5e8a17b41556fa1a877822d9f8b06834433128627535a54e73659d701c
importance: 5
confidence: 1
---
# Summary

The agent discovered the 'dxf-vector-files' skill which provides a structured workflow for handling CAD files. It details how to identify DXF types, inspect entity structures, apply color schemes (by size, position, or random), and render headless previews.

## Facts
- The skill uses ezdxf for inspecting, recoloring, and transforming DXF drawings.
- DXFs uploaded as images land in /Users/davec/.hermes/images/.
- Workflow requires identifying real file type (ASCII vs Binary) before processing.
- Colorization can be done via RGB assignment per entity or using ACI colors.
- Non-destructive rule: Always save variants like <name>_colorized_<scheme>.dxf instead of overwriting originals.
- Previewing requires flattening splines or using ezdxf.addons.drawing with Matplotlib's Agg backend.

## Concepts
- ezdxf
- DXF colorization
- vector graphics processing
- headless rendering
- CAD workflows

## Files
- `/Users/davec/.hermes/images/`

_Importance: 5 · Confidence: 1_
