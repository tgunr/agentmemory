---
type: file_edit
title: Patched raster-inlay-previews skill with topology and edge-case guidance
description: Expanded the skill's notes on flood-fill region classification
resource: agentmemory://observation/obs_mx9ao9g5_afef5145c53d
tags: ["flood-fill region classification", "even-odd topology", "raster inlay previews", "connected components", "file_edit"]
timestamp: 2026-12-04T18:05:50.933023+00:00
source: agentmemory
session_id: 20261204_113509_4beb45
importance: 6
confidence: 1
---
# Summary

A patch was applied to the "raster-inlay-previews" skill, expanding its guidance beyond basic flood-fill heuristics to include a detailed browser-only topology test (8-connectivity ink, 4-neighbor light graph, BFS exterior, even-odd distance coloring) and edge-case warnings about one-pixel gaps, self-intersecting paths, and feathering. The intent is to improve raster region classification accuracy while flagging uncertainty and avoiding manufacturing-correctness claims.

## Facts
- Skill "raster-inlay-previews" patched via skill_manage with one patch operation.
- Original bullet retained: flood-fill light pixels with 4-connected components, excluding edge-connected and tiny regions; a dominant frame-spanning region containing smaller regions can be backing, not inlay.
- Added: stronger browser-only topology test using 8-connectivity ink labeling, 4-neighbor adjacency graph with 4-connected light labels, BFS from exterior light; under even-odd convention treat distance-2 light region as backing, color distances 4, 8, ... and leave 6, 10, ... black.
- Added fallbacks for edge-clipped ink, multiple/split backgrounds, or no inlays; never exclude a region by area alone since valid inlays can be very large.
- Added: a one-pixel gap can silently merge an inlay into backing even at high confidence; closed paths may self-intersect or lose subpixel regions; compare with source DXFs and user-confirmed examples; expose manual region corrections; avoid manufacturing-correctness claims; restrict edge feathering.
- Tool result: success true, 1 operation applied.

## Concepts
- flood-fill region classification
- even-odd topology
- raster inlay previews
- connected components

## Files
- `skill:raster-inlay-previews`

_Importance: 6 · Confidence: 1_
