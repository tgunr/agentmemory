---
type: FileRead
title: Raster inlay previews skill documentation
description: Loaded the raster-inlay-previews skill guidance for visual-only inlay simulations
resource: agentmemory://observation/obs_mx9fw0l9_f33ab075b82b
tags: ["raster inlay preview", "canvas compositing", "flood fill 4-connected components", "8-connectivity ink labeling", "contrast-relative threshold", "perceptual stroke lift", "fileread"]
timestamp: 2026-12-04T20:31:50.781822+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

The skill_view call returned the full raster-inlay-previews skill content. It defines visual-only inlay simulation rules covering raster preprocessing, region topology, polarity conventions, contrast handling for faint designs, and epoxy color rendering. These guidelines constrain how canvas previews should composite and color inlay regions without claiming manufacturing accuracy.

## Facts
- Skill "raster-inlay-previews" version 1.0.0 by Hermes Agent, related to visual-design
- Process cached monochrome PNGs at natural dimensions; composite transparency onto white, reject materially colored or oversized images, retain original on failure
- Solid and random panel-inlay previews show design as black shapes/linework over colored inlay, not reversed; gold-on-black line art stays a separate view
- Flood-fill light pixels with 4-connected components, excluding edge-connected and tiny regions; a closed outer frame encloses both panel field and nested shapes
- For black-design-on-colored-inlay, BFS topology from exterior light: color spanning field at distance 2 and nested regions at 6, 10, ...; leave distances 4, 8, ... black
- One-pixel gaps can merge inlay into backing; compare with source DXFs and user-confirmed examples, expose manual region corrections, never claim manufacturing correctness
- Sparse mostly-white images with antialiased strokes never reaching dark gray need a contrast-relative line threshold gated on image statistics
- Gold-on-black linework needs perceptual lift of antialiased stroke intensity, thumbnail-size contrast measurement, and restrained one-pixel soft edge on high-res previews
- Subtract dominant uniform light-gray background before boosting so distant white backgrounds stay black
- Random epoxy inlays render as discrete solid colors like stained glass, never gradient or blended rainbow; keep design black

## Concepts
- raster inlay preview
- canvas compositing
- flood fill 4-connected components
- 8-connectivity ink labeling
- contrast-relative threshold
- perceptual stroke lift

_Importance: 5 · Confidence: 1_
