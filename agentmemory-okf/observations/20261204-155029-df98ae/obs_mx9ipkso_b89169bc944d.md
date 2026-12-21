---
type: Observation
title: Viewed raster-inlay-previews skill documentation
description: skill_view returned detailed guide for building approximate raster inlay previews
resource: agentmemory://observation/obs_mx9ipkso_b89169bc944d
tags: ["raster-inlay-previews", "monochrome raster processing", "flood-fill connectivity", "adjacency graph BFS", "visual-design", "observation"]
timestamp: 2026-12-04T21:50:49.224253+00:00
source: agentmemory
session_id: 20261204_155029_df98ae
importance: 3
confidence: 1
---
# Summary

A skill_view call retrieved the raster-inlay-previews skill documentation, which describes algorithms for visual-only inlay simulations from cached monochrome raster previews, including region detection, connectivity, adjacency graph analysis, and rendering considerations. This matters as reference context for implementing raster inlay preview generation in the codebase.

## Facts
- Skill name: raster-inlay-previews, version 1.0.0, author Hermes Agent, license MIT
- Tags: canvas, preview, raster, inlay; related skill: visual-design
- Processes cached monochrome PNGs at natural dimensions; composites transparency onto white; rejects materially colored images and oversized inputs
- Uses 4-connectivity for light regions and 8-connectivity for ink; builds adjacency graph and BFS from exterior light as topology evidence
- Does not hardcode universal depth or parity; pockets can appear at depth 2, 4, or 6 depending on contour behavior
- Handles one-pixel gap merging, subpixel strokes, antialiasing thresholds, and gold-on-black linework visibility

## Concepts
- raster-inlay-previews
- monochrome raster processing
- flood-fill connectivity
- adjacency graph BFS
- visual-design

## Files
- `skill://raster-inlay-previews`

_Importance: 3 · Confidence: 1_
