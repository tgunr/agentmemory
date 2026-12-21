---
type: discovery
title: raster-inlay-previews skill documentation retrieved
description: skill_view tool call for name: raster-inlay-previews
resource: agentmemory://observation/obs_mx9gf65n_5324bae13ebc
tags: ["raster inlay previews", "monochrome PNG compositing", "4-connected flood-fill", "8-connectivity ink labeling", "BFS adjacency graph topology", "gold-on-black linework", "epoxy stained-glass rendering", "discovery"]
timestamp: 2026-12-04T20:46:44.459940+00:00
source: agentmemory
session_id: 20261204_144636_2ee081
importance: 4
confidence: 1
---
# Summary

The skill_view tool retrieved documentation for the raster-inlay-previews skill, which details algorithms and conventions for building approximate raster inlay previews from monochrome PNGs. The guidance covers region detection via flood-fill and BFS-based adjacency graphs, polarity rules for black-design-on-colored-inlay, gold-on-black linework handling, and epoxy stained-glass rendering. This matters because it defines visual-only simulation behavior that must not be mistaken for CAD topology or manufacturing specifications.

## Facts
- Skill name: raster-inlay-previews, version 1.0.0, author: Hermes Agent, license: MIT
- Tags: canvas, preview, raster, inlay; related skill: visual-design
- Purpose: visual-only inlay simulations built from cached monochrome raster previews
- Processes cached monochrome PNGs at natural dimensions; composites transparency onto white; rejects materially colored and oversized inputs
- Uses four-connected flood-fill for light pixels, excluding edge-connected and tiny regions; does not treat every enclosed component as same material
- Uses 8-connectivity ink labeling, 4-neighbor adjacency graph, and BFS from exterior light for topology testing
- Gold-on-black line art kept as separate view; black shapes and linework over colored inlay, not reversed
- Epoxy previews render random inlays as discrete solid colors like stained glass; design kept black
- Uses contrast-relative line threshold for sparse, mostly white images with antialiased strokes

## Concepts
- raster inlay previews
- monochrome PNG compositing
- 4-connected flood-fill
- 8-connectivity ink labeling
- BFS adjacency graph topology
- gold-on-black linework
- epoxy stained-glass rendering

_Importance: 4 · Confidence: 1_
