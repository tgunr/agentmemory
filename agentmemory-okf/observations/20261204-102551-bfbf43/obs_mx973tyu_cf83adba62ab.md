---
type: discovery
title: Skill Discovery: dxf-vector-files
description: Information about ezdxf-based CAD manipulation and colorization
resource: agentmemory://observation/obs_mx973tyu_cf83adba62ab
tags: ["ezdxf", "CAD vector manipulation", "DXF colorization", "headless rendering", "non-destructive CAD workflow", "discovery"]
timestamp: 2026-12-04T16:25:58.902372+00:00
source: agentmemory
session_id: 20261204_102551_bfbf43
importance: 5
confidence: 1
---
# Summary

The agent discovered the capabilities of the dxf-vector-files skill. This includes technical workflows for identifying file types, surveying DXF structure, colorizing entities based on size or position, and rendering previews using ezdxf and matplotlib.

## Facts
- The 'dxf-vector-files' skill uses ezdxf for inspecting, recoloring, and transforming DXF drawings.
- Uploaded files in /Users/davec/.hermes/images/ may have incorrect extensions; use 'file' and 'strings' to detect real DXF headers.
- DXFs should be treated as vector databases, not pixel images; avoid using PIL/OpenCV directly on them.
- Colorization workflow involves setting entity RGB values via ezdxf.colors.rgb2int.
- Non-destructive rule: Always save colorized variants (e.g., name_colorized_scheme.dxf) rather than overwriting originals.
- Headless rendering to PNG is achieved via ezdxf.addons.drawing with matplotlib's Agg backend.

## Concepts
- ezdxf
- CAD vector manipulation
- DXF colorization
- headless rendering
- non-destructive CAD workflow

## Files
- `/Users/davec/.hermes/images/`

_Importance: 5 · Confidence: 1_
