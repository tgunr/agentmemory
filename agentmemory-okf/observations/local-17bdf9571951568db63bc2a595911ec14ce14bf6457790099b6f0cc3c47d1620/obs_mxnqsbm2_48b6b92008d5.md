---
type: discovery
title: Skill Discovery: dxf-vector-files
description: Detailed documentation for DXF manipulation using ezdxf
resource: agentmemory://observation/obs_mxnqsbm2_48b6b92008d5
tags: ["ezdxf", "CAD file manipulation", "vector graphics", "non-destructive editing", "headless rendering", "discovery"]
timestamp: 2026-12-14T20:45:40.682458+00:00
source: agentmemory
session_id: local-17bdf9571951568db63bc2a595911ec14ce14bf6457790099b6f0cc3c47d1620
importance: 5
confidence: 1
---
# Summary

The agent discovered the capabilities and technical workflows for the 'dxf-vector-files' skill. This provides critical instructions on how to handle CAD files, avoid treating them as rasters, and implement non-destructive colorization workflows using ezdxf.

## Facts
- The skill 'dxf-vector-files' is used to colorize, inspect, and transform DXF drawings using the ezdxf library.
- DXF files uploaded as images are stored in /Users/davec/.hermes/images/.
- Identification of DXF files should be done via 'file <path>' or inspecting headers for 'SECTION'/'HEADER' markers rather than using PIL/OpenCV.
- Colorization is achieved by setting entity RGB values: e.rgb = (r, g, b).
- Rendering for previews requires ezdxf.addons.drawing with matplotlib's Agg backend for headless operation.
- Workflow rule: Always save colorized variants with a suffix (e.g., _colorized_scheme.dxf) and never overwrite the original.

## Concepts
- ezdxf
- CAD file manipulation
- vector graphics
- non-destructive editing
- headless rendering

## Files
- `/Users/davec/.hermes/images/`

_Importance: 5 · Confidence: 1_
