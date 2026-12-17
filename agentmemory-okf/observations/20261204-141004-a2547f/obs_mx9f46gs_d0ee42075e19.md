---
type: discovery
title: Skill Discovery: raster-inlay-previews
description: Retrieved documentation for raster inlay preview generation
resource: agentmemory://observation/obs_mx9f46gs_d0ee42075e19
tags: ["raster inlay simulation", "4-connected components", "8-connectivity adjacency graph", "perceptual color lift", "flood-fill topology", "raster-inlay-previews", "discovery"]
timestamp: 2026-12-04T20:10:12.028541+00:00
source: agentmemory
session_id: 20261204_141004_a2547f
importance: 5
confidence: 1
---
# Summary

The agent discovered the 'raster-inlay-previews' skill, which contains detailed algorithmic instructions for simulating inlay previews. This includes specific topological rules for connected components, connectivity-based coloring, and handling subpixel/antialiased stroke visibility.

## Facts
- Skill is used for building approximate raster inlay previews from cached monochrome PNGs.
- Uses 4-connectivity for flood-filling light pixels and 8-connectivity for ink labeling to build adjacency graphs.
- Specific polarity requirement: black shapes/linework over colored inlay (not vice versa).
- Implements a distance-based coloring scheme (distance 2, 6, 10... for color; 4, 8... for black) to simulate nested regions.
- Requires perceptual lift for antialiased strokes to maintain visibility of gold-on-black linework.

## Concepts
- raster inlay simulation
- 4-connected components
- 8-connectivity adjacency graph
- perceptual color lift
- flood-fill topology
- raster-inlay-previews

## Files
- `raster-inlay-previews`

_Importance: 5 · Confidence: 1_
