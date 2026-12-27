---
type: subagent
title: raster-inlay-previews skill documentation retrieved
description: skill_view tool returned skill raster-inlay-previews v1.0.0 by Hermes Agent
resource: agentmemory://observation/obs_mx9cgwj5_b36f7cad3e6d
tags: ["raster inlay previews", "flood-fill region detection", "4-connected and 8-connected components", "linear light compositing", "lazy image loading", "subagent"]
timestamp: 2026-12-04T18:56:06.833331+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned the full documentation for the raster-inlay-previews skill, which defines how to build approximate raster inlay previews from cached monochrome PNGs. It covers region detection via flood-fill and graph BFS, color polarity rules, linear-light compositing for gold-on-black strokes, and lazy viewport-synchronized rendering, serving as a reference for implementing inlay preview visuals without claiming manufacturing correctness.

## Facts
- Skill name: raster-inlay-previews, version 1.0.0, author Hermes Agent, license MIT
- Tags: canvas, preview, raster, inlay; related skill: visual-design
- Process cached monochrome PNGs at natural dimensions; composite transparency onto white; reject materially colored and oversized inputs; retain original on failure
- Flood-fill light pixels using four-connected components, excluding edge-connected and tiny regions; closed outer frame encloses panel field and nested shapes
- Ink labeled with 8-connectivity; 4-neighbor adjacency graph built with 4-connected light labels; BFS from exterior light
- For black-design-on-colored-inlay convention, color credible spanning field at distance 2 and nested regions at 6, 10, ...; leave distance 4, 8, ... black
- Composite gold-on-black strokes in linear light rather than multiplying sRGB channels to avoid dim antialiased strokes
- Process images lazily near viewport; invalidate async results on style change; synchronize enlarged view with thumbnail; use object-fit: contain preserving PNG aspect ratio
- Expose preview styles inside enlarged dialog and above the grid

## Concepts
- raster inlay previews
- flood-fill region detection
- 4-connected and 8-connected components
- linear light compositing
- lazy image loading

_Importance: 5 · Confidence: 1_
