---
type: discovery
title: Skill Discovery: dxf-vector-files
description: Information on DXF manipulation using ezdxf
resource: agentmemory://observation/obs_mx90hhi4_8f19aec17c51
tags: ["ezdxf", "DXF colorization", "vector graphics processing", "headless rendering", "CAD workflow", "discovery"]
timestamp: 2026-12-04T13:20:38.620089+00:00
source: agentmemory
session_id: 20261204_072028_f252ec
importance: 5
confidence: 1
---
# Summary

The agent discovered the capabilities of the 'dxf-vector-files' skill. This provides a technical workflow for handling CAD files, including identification, structural survey, colorization, and headless raster preview generation.

## Facts
- The skill 'dxf-vector-files' is used for colorizing, inspecting, and transforming DXF drawings via the ezdxf library.
- DXF files uploaded to the system may be misidentified as images and stored in /Users/davec/.hermes/images/.
- Verification of DXF type should be done using 'file' and 'head' commands to check for ASCII markers (SECTION/HEADER/ENTITIES) or binary markers.
- Colorization strategies include ranking by size (area), position (centroid), or random palettes.
- Non-destructive workflow rule: Always deliver variants (e.g., _colorized_scheme.dxf) rather than overwriting the original.
- Rendering DXF to PNG for previews requires ezdxf.addons.drawing with the Matplotlib 'Agg' backend for headless operation.

## Concepts
- ezdxf
- DXF colorization
- vector graphics processing
- headless rendering
- CAD workflow

## Files
- `/Users/davec/.hermes/images/`

_Importance: 5 · Confidence: 1_
