---
type: discovery
title: Skill Discovery: raster-inlay-previews
description: Retrieving capabilities for approximate raster inlay simulations
resource: agentmemory://observation/obs_mx9d7yur_0e4e91c25492
tags: ["raster inlay previews", "4-connected components", "8-connectivity", "monochrome raster preview", "linear light compositing", "topology testing", "discovery"]
timestamp: 2026-12-04T19:17:09.555237+00:00
source: agentmemory
session_id: 20261204_131703_ec3098
importance: 5
confidence: 1
---
# Summary

Discovered the 'raster-inlay-previews' skill, which outlines the technical requirements for simulating raster inlays. It details specific algorithms for connectivity analysis (4-connected components vs 8-connectivity), compositing logic (linear light for gold-on-black), and error handling for subpixel geometry issues.

## Facts
- The skill is used for visual-only inlay simulations from cached monochrome PNGs.
- Uses 4-connectivity for flood-filling light pixels and 8-connectivity for ink labeling/topology testing.
- Follows a specific design convention: black shapes/linework over colored inlay (black-design-on-colored-inlay).
- Requires handling of subpixel rasterization errors and one-pixel gaps that can merge regions.
- Implements lazy processing near the viewport and asynchronous result invalidation.

## Concepts
- raster inlay previews
- 4-connected components
- 8-connectivity
- monochrome raster preview
- linear light compositing
- topology testing

_Importance: 5 · Confidence: 1_
