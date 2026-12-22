---
type: discovery
title: View raster-inlay-previews skill documentation
description: skill_view tool returned skill details and usage guide
resource: agentmemory://observation/obs_mx9h00x3_49e7a2ac060a
tags: ["raster inlay previews", "monochrome raster processing", "flood fill connectivity", "inlay simulation", "discovery"]
timestamp: 2026-12-04T21:02:57.447494+00:00
source: agentmemory
session_id: 20261204_144635_356f49
importance: 3
confidence: 1
---
# Summary

A skill_view call retrieved the raster-inlay-previews skill documentation, which describes how to build approximate raster inlay previews from cached monochrome PNGs. The guide covers flood-fill region detection, connectivity-based graph traversal for field/nested region classification, contrast-relative line thresholds for faint strokes, perceptual boosts for gold-on-black linework, and solid-color rendering for epoxy pockets. This matters because it defines visual-only inlay simulation rules that must not be mistaken for manufacturing specifications.

## Facts
- Tool name: skill_view, skill name: raster-inlay-previews
- Task ID: sa-0-ed4c96e9, tool call ID: call_r3Pys4rQo4TaomyRAYsNczGb
- Duration: 102 ms, status: ok, no error
- Skill version: 1.0.0, author: Hermes Agent, license: MIT
- Tags: canvas, preview, raster, inlay; related skill: visual-design
- Processes cached monochrome PNGs at natural dimensions, composites transparency onto white
- Uses black shapes and linework over colored inlay for solid and random panel-inlay previews
- Flood-fills light pixels via four-connected components, excluding edge-connected and tiny regions
- Labels ink with 8-connectivity, builds 4-neighbor adjacency graph with 4-connected light labels, BFS from exterior light
- Colors credible spanning field at distance 2, nested regions at 6, 10, …; leaves distance 4, 8, … black
- Uses contrast-relative line threshold for sparse, mostly white images with faint antialiased strokes
- Applies perceptual lift to antialiased gold-on-black stroke intensity; subtracts dominant uniform light-gray background before boosting
- Renders epoxy previews with each genuine discrete pocket as one solid palette color; background and linework are black

## Concepts
- raster inlay previews
- monochrome raster processing
- flood fill connectivity
- inlay simulation

## Files
- `skill://raster-inlay-previews`

_Importance: 3 · Confidence: 1_
