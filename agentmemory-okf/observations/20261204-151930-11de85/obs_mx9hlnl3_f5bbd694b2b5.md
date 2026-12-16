---
type: discovery
title: Skill Discovery: dxf-vector-files
description: Information on handling and colorizing DXF files using ezdxf
resource: agentmemory://observation/obs_mx9hlnl3_f5bbd694b2b5
tags: ["ezdxf", "DXF vector processing", "CAD file manipulation", "headless raster rendering", "non-destructive CAD workflow", "discovery"]
timestamp: 2026-12-04T21:19:46.599676+00:00
source: agentmemory
session_id: 20261204_151930_11de85
importance: 5
confidence: 1
---
# Summary

The user discovered the 'dxf-vector-files' skill, which provides a detailed workflow for inspecting, colorizing, and previewing DXF drawings. This is critical for correctly processing CAD files as vector data rather than images.

## Facts
- DXF files should be treated as vector databases, not pixels; avoid using PIL/OpenCV on them.
- Identification of DXF type (ASCII vs Binary) can be done via `head -c 2000 <path> | strings`.
- Colorization can be achieved per-entity using `ezdxf` by setting `e.rgb` or `e.dxf.color`.
- Rendering DXF to raster for previews requires `ezdxf.addons.drawing` with `MatplotlibBackend` and the `Agg` backend for headless operation.
- A non-destructive workflow rule: always save colorized variants (e.g., `<name>_colorized_<scheme>.dxf`) rather than overwriting the original.

## Concepts
- ezdxf
- DXF vector processing
- CAD file manipulation
- headless raster rendering
- non-destructive CAD workflow

## Files
- `/Users/davec/.hermes/images/`

_Importance: 5 · Confidence: 1_
