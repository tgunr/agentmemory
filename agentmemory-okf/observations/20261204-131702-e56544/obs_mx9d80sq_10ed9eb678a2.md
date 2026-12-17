---
type: discovery
title: Skill Discovery: raster-inlay-previews
description: Details on implementing approximate raster inlay visual simulations
resource: agentmemory://observation/obs_mx9d80sq_10ed9eb678a2
tags: ["raster inlay simulation", "4-connected components", "8-connectivity adjacency graph", "linear light compositing", "contrast-relative line threshold", "monochrome PNG processing", "discovery"]
timestamp: 2026-12-04T19:17:12.074348+00:00
source: agentmemory
session_id: 20261204_131702_e56544
importance: 5
confidence: 1
---
# Summary

The agent discovered the 'raster-inlay-previews' skill, which defines the logic for simulating material inlays using raster graphics. This includes specific topological algorithms, compositing rules, and handling of subpixel/anti-aliased geometry to ensure visual accuracy without claiming CAD-level precision.

## Facts
- Used for visual-only inlay simulations from cached monochrome PNGs.
- Implements a specific convention: black design/linework over colored inlay.
- Employs 4-connectivity for flood-filling light pixels and 8-connectivity for ink labeling to build adjacency graphs.
- Uses a distance-based coloring pattern (distance 2, 6, 10... for color; 4, 8... for black) to simulate nested regions.
- Requires contrast-relative line thresholds for sparse/white images to prevent subpixel SVG loss.
- Gold-on-black strokes should use linear light compositing instead of sRGB multiplication.
- Each detected continuous inlay region receives a deterministic, varied palette color.

## Concepts
- raster inlay simulation
- 4-connected components
- 8-connectivity adjacency graph
- linear light compositing
- contrast-relative line threshold
- monochrome PNG processing

## Files
- `raster-inlay-previews`

_Importance: 5 · Confidence: 1_
