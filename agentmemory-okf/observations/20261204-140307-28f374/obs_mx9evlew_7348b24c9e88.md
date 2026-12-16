---
type: discovery
title: Skill Definition: raster-inlay-previews
description: Technical guidelines for generating approximate raster inlay simulations
resource: agentmemory://observation/obs_mx9evlew_7348b24c9e88
tags: ["raster inlay previews", "4-connectivity", "8-connectivity", "BFS (Breadth-First Search)", "perceptual lift", "topology test", "monochrome PNG compositing", "discovery"]
timestamp: 2026-12-04T20:03:31.496528+00:00
source: agentmemory
session_id: 20261204_140307_28f374
importance: 6
confidence: 1
---
# Summary

The system retrieved the 'raster-inlay-previews' skill definition, which outlines the specific algorithmic and visual logic required to simulate material inlays using raster data. This includes complex graph-based topology tests and specific color/polarity rules to ensure visual fidelity without claiming manufacturing precision.

## Facts
- Uses cached monochrome PNGs composited with transparency onto white.
- Follows a convention of black shapes/linework over colored inlay.
- Uses 4-connectivity for flood-filling light pixels to identify regions.
- Employs a graph-based topology test: 8-connectivity for ink, 4-neighbor adjacency for light labels, and BFS from exterior.
- Implements specific distance-based coloring (e.g., distance 2, 6, 10 for color; 4, 8 for black) to create pattern variations.
- Requires perceptual lift for gold-on-black linework to maintain visibility.
- Must gate line threshold adjustments on image statistics to prevent gray backgrounds from becoming linework.

## Concepts
- raster inlay previews
- 4-connectivity
- 8-connectivity
- BFS (Breadth-First Search)
- perceptual lift
- topology test
- monochrome PNG compositing

_Importance: 6 · Confidence: 1_
