---
type: discovery
title: DXF vector files skill overview
description: ezdxf-based inspection, colorization, and rendering of DXF drawings
resource: agentmemory://observation/obs_mx9a02ac_d4dba30075d3
tags: ["ezdxf", "DXF colorization", "CAD vector drawings", "matplotlib Agg backend", "discovery"]
timestamp: 2026-12-04T17:47:01.908758+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 4
confidence: 1
---
# Summary

Viewed the dxf-vector-files skill, which documents the full workflow for inspecting, colorizing, and rendering DXF vector drawings with ezdxf. Key guidance includes identifying DXF-as-image uploads, per-entity true-color colorization schemes, dark-background previews, round-trip verification, and non-destructive variant delivery.

## Facts
- Skill "dxf-vector-files" v1.0.0 by hermes-curator; tags: dxf, ezdxf, cad, vector, colorize, preview
- Chat uploads land in /Users/davec/.hermes/images/ with image extensions regardless of true file type; always run `file` and `head` to identify DXF before image tools
- Workflow: survey entity types via ezdxf Counter, colorize per entity with true color (rgb2int), preview via ezdxf.addons.drawing or flattened splines in matplotlib
- Render on dark background when source colors are light; verify round-trip by re-reading saved DXF
- Deliver variants as <name>_colorized_<scheme>.dxf alongside source; never modify original
- Headless batch rendering uses matplotlib Agg backend before importing pyplot

## Concepts
- ezdxf
- DXF colorization
- CAD vector drawings
- matplotlib Agg backend

## Files
- `/Users/davec/.hermes/images/`

_Importance: 4 · Confidence: 1_
