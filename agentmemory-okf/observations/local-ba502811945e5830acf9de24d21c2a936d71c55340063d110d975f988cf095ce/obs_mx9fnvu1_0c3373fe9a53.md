---
type: FileRead
title: Viewed raster-inlay-previews skill definition
description: Skill for visual-only inlay simulations from cached monochrome raster previews
resource: agentmemory://observation/obs_mx9fnvu1_0c3373fe9a53
tags: ["raster inlay previews", "monochrome PNG compositing", "flood fill 4-connected components", "8-connectivity ink labeling", "BFS topology distance coloring", "contrast-relative line threshold", "perceptual stroke lift", "fileread"]
timestamp: 2026-12-04T20:25:31.369720+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

Loaded the raster-inlay-previews skill, which documents conventions for building approximate raster inlay previews from cached monochrome PNGs. It covers polarity rules, flood-fill/topology labeling, contrast handling for faint strokes, gold linework brightness, and the user's preference for distinct solid colors over gradients. The returned content was truncated.

## Facts
- Skill "raster-inlay-previews" v1.0.0 by Hermes Agent; tags canvas, preview, raster, inlay; related skill visual-design
- Process cached monochrome PNGs at natural dimensions; composite transparency onto white; reject materially colored or oversized inputs; retain original on failure
- For solid/random panel-inlay previews, render design as black shapes/linework over colored inlay (not reversed); gold-on-black line art is a separate view
- Flood-fill light pixels with 4-connected components, excluding edge-connected and tiny regions; outer frame encloses both panel field and nested shapes
- Browser topology test: label ink with 8-connectivity, build 4-neighbor adjacency graph with 4-connected light labels, BFS from exterior light; color spanning field at distance 2 and nested regions at 6, 10...; leave distances 4, 8... black; fall back on edge-clipped ink or ambiguous/split fields
- One-pixel gaps can merge inlay into backing; closed paths may self-intersect or lose subpixel regions; compare with source DXFs; expose manual region corrections; restrict edge feathering
- For sparse white images whose antialiased strokes never reach dark gray, use a contrast-relative line threshold gated on image statistics so subpixel SVG strokes are not dropped
- Gold-on-black linework needs perceptual lift of antialiased stroke intensity, thumbnail contrast measurement, one-pixel soft edge on high-res previews; keep distant white backgrounds black by subtracting dominant uniform light-gray background before boosting
- User rejects blended/gradient random inlay; use distinct solid colors; when detected inlay is one connected field, extra color boundaries are visual segmentation only
- Content was truncated in tool output

## Concepts
- raster inlay previews
- monochrome PNG compositing
- flood fill 4-connected components
- 8-connectivity ink labeling
- BFS topology distance coloring
- contrast-relative line threshold
- perceptual stroke lift

## Files
- `skill:raster-inlay-previews`

_Importance: 5 · Confidence: 1_
