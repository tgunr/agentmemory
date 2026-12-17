---
type: discovery
title: Skill Discovery: raster-inlay-previews
description: Technical documentation for raster inlay preview generation
resource: agentmemory://observation/obs_mx9f46mp_dcfa39c41913
tags: ["raster inlay simulation", "4-connectivity component labeling", "8-connectivity adjacency graph", "perceptual brightness lift", "contrast-relative line thresholding", "topology testing", "discovery"]
timestamp: 2026-12-04T20:10:12.241662+00:00
source: agentmemory
session_id: 20261204_141003_59df10
importance: 5
confidence: 1
---
# Summary

The agent discovered the 'raster-inlay-previews' skill, which outlines specific algorithmic approaches for simulating material inlays using raster processing. It details graph-based topology testing (BFS from exterior light) and color/contrast management strategies to ensure visual fidelity in previews.

## Facts
- Used for building approximate visual-only raster inlay simulations from cached monochrome PNGs.
- Technique involves compositing transparency onto white and using 4-connectivity/8-connectivity graph analysis for region detection.
- Implements a specific visual convention: black design/linework over colored inlay.
- Requires contrast-relative line thresholds for sparse, mostly white images to prevent subpixel SVG strokes from vanishing.
- Uses perceptual lift for gold-on-black linework to maintain visibility in downscaled thumbnails.

## Concepts
- raster inlay simulation
- 4-connectivity component labeling
- 8-connectivity adjacency graph
- perceptual brightness lift
- contrast-relative line thresholding
- topology testing

_Importance: 5 · Confidence: 1_
