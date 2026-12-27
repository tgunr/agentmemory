---
type: conversation
title: View raster-inlay-previews skill documentation
description: skill_view tool returned skill definition for raster inlay preview generation
resource: agentmemory://observation/obs_mx9du2nz_da4eb9894933
tags: ["raster inlay previews", "monochrome PNG processing", "connected components flood fill", "8-connectivity topology test", "linear light compositing", "lazy viewport rendering", "conversation"]
timestamp: 2026-12-04T19:34:20.927420+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 4
confidence: 1
---
# Summary

The agent viewed the raster-inlay-previews skill documentation, which details how to build visual-only inlay simulations from cached monochrome raster previews. The skill covers region detection, topology testing, color polarity, contrast-relative thresholds, linear light compositing, deterministic palette assignment, and lazy viewport-based processing with fallback behavior. This matters because it defines the complete algorithm for generating inlay preview images in the system.

## Facts
- Skill name: raster-inlay-previews, version 1.0.0, author: Hermes Agent, license: MIT
- Tags: canvas, preview, raster, inlay; related skill: visual-design
- Purpose: Build approximate raster inlay previews from cached monochrome PNGs at natural dimensions
- Key rules: composite transparency onto white, reject materially colored/oversized inputs, retain original on failure
- Region detection: flood-fill light pixels with 4-connected components, exclude edge-connected and tiny regions
- Topology test: label ink with 8-connectivity, build 4-neighbor adjacency graph, BFS from exterior light
- Color convention: credible spanning field at distance 2, nested regions at 6, 10, …; leave distance 4, 8, … black
- Gold-on-black strokes composited in linear light, not multiplied sRGB channels
- Each connected inlay region gets deterministic varied palette color; one continuous inlay receives one random color
- Lazy processing near viewport; invalidate async results on style change; synchronize enlarged view with thumbnail

## Concepts
- raster inlay previews
- monochrome PNG processing
- connected components flood fill
- 8-connectivity topology test
- linear light compositing
- lazy viewport rendering

## Files
- `raster-inlay-previews`

_Importance: 4 · Confidence: 1_
