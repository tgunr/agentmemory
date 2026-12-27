---
type: discovery
title: Viewed raster-inlay-previews skill documentation
description: skill_view returned definition for raster-inlay-previews v1.0.0
resource: agentmemory://observation/obs_mx9gfafm_e06e9d180bdb
tags: ["raster inlay preview generation", "monochrome PNG region detection", "connected components flood fill", "polarity convention validation", "gold-on-black linework", "contrast-relative line threshold", "epoxy preview stained glass colors", "discovery"]
timestamp: 2026-12-04T20:46:50.002050+00:00
source: agentmemory
session_id: 20261204_144635_356f49
importance: 5
confidence: 1
---
# Summary

The agent retrieved the `raster-inlay-previews` skill definition via `skill_view`. The documentation details rules for building approximate raster inlay previews from cached monochrome PNGs, including region detection with connected components, polarity conventions validated against user references, topology testing with BFS from exterior light, contrast-relative thresholds, gold-on-black linework boosting, and epoxy preview rendering as discrete solid colors.

## Facts
- Tool: skill_view with name raster-inlay-previews; duration 791 ms; status ok; no error
- Skill version 1.0.0, author Hermes Agent, license MIT; tags canvas, preview, raster, inlay; related skills visual-design
- Processes cached monochrome PNGs at natural dimensions; composites transparency onto white; rejects materially colored images and oversized inputs
- Uses four-connected flood-fill of light pixels excluding edge-connected and tiny regions; validates desired colored-versus-black polarity against user reference rather than guessing backing
- Browser topology test: 8-connectivity ink labels, 4-neighbor adjacency graph, BFS from exterior light; black-design-on-colored-inlay convention colors spanning field at distance 2 and nested regions at 6, 10, ... leaving distance 4, 8, ... black
- Warns one-pixel gaps can merge inlay into backing; closed paths may self-intersect when rasterized; recommends comparing with source DXFs and exposing manual region corrections
- Contrast-relative line threshold for sparse mostly white images; perceptual lift for gold-on-black linework; subtract dominant uniform light-gray background before boosting
- Epoxy previews render random inlays as discrete solid colors like stained glass, never gradients or blended rainbows

## Concepts
- raster inlay preview generation
- monochrome PNG region detection
- connected components flood fill
- polarity convention validation
- gold-on-black linework
- contrast-relative line threshold
- epoxy preview stained glass colors

_Importance: 5 · Confidence: 1_
