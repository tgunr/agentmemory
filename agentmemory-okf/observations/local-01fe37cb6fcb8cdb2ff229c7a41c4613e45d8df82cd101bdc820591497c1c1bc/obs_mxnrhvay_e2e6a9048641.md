---
type: discovery
title: Skill Discovery: dxf-vector-files
description: Details on DXF manipulation and colorization using ezdxf
resource: agentmemory://observation/obs_mxnrhvay_e2e6a9048641
tags: ["ezdxf", "vector graphics manipulation", "CAD file processing", "headless rendering", "non-destructive file editing", "discovery"]
timestamp: 2026-12-14T21:05:32.602618+00:00
source: agentmemory
session_id: local-01fe37cb6fcb8cdb2ff229c7a41c4613e45d8df82cd101bdc820591497c1c1bc
importance: 5
confidence: 1
---
# Summary

The agent discovered a specialized skill for handling DXF vector files. This includes specific workflows for entity surveying, RGB colorization per shape, and headless raster preview generation for CAD drawings.

## Facts
- The skill "dxf-vector-files" is used for colorizing DXF drawings and detecting DXF files uploaded as images.
- Uploaded "images" that are actually DXFs are stored in `/Users/davec/.hermes/images/`.
- Workflow requires identifying file type via `head -c 2000 <path> | strings` (ASCII vs Binary DXF).
- Colorization is achieved using `ezdxf` by setting `e.rgb` or `e.dxf.color = rgb2int((r,g,b))`.
- Previewing requires `ezdxf.addons.drawing` with `MatplotlibBackend` and `matplotlib.use("Agg")` for headless rendering.
- Non-destructive rule: Always save variants as `<name>_colorized_<scheme>.dxf` instead of overwriting the original.

## Concepts
- ezdxf
- vector graphics manipulation
- CAD file processing
- headless rendering
- non-destructive file editing

## Files
- `/Users/davec/.hermes/images/`

_Importance: 5 · Confidence: 1_
