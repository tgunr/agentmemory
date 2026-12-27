---
type: discovery
title: raster-inlay-previews skill loaded
description: Visual-only inlay simulations from cached monochrome raster previews
resource: agentmemory://observation/obs_mx9anu99_a7f02f15a487
tags: ["raster inlay previews", "flood-fill region detection", "linear light compositing", "lazy loading IntersectionObserver", "discovery"]
timestamp: 2026-12-04T18:05:31.245414+00:00
source: agentmemory
session_id: 20261204_113509_4beb45
importance: 5
confidence: 1
---
# Summary

The raster-inlay-previews skill provides guidance for building approximate raster inlay previews from cached monochrome PNGs. It covers compositing, region detection heuristics, color assignment, lazy loading, modal synchronization, and testing expectations.

## Facts
- Skill path: raster-inlay-previews/SKILL.md under /Users/davec/.hermes/skills
- Process cached monochrome PNGs at natural dimensions; composite transparency onto white, reject materially colored or oversized inputs, retain original on failure
- Keep panel backing and design linework black; color only inlay areas with antialiased edges against black; gold-on-black line art stays separate view
- Flood-fill light pixels via 4-connected components, excluding edge-connected and tiny regions; a dominant frame-spanning region containing smaller regions may be backing, not inlay
- Use contrast-relative line threshold for sparse mostly-white images so subpixel SVG strokes survive; gate on image statistics
- Composite gold-on-black strokes in linear light, not sRGB multiply; gently boost faint sparse linework
- Each region gets deterministic varied palette color plus separate solid-color choice; show approximation warning and per-image original-fallback status
- Lazy-load images near viewport; invalidate async results on style change; sync enlarged view with thumbnail; use object-fit contain and preserve PNG aspect ratio
- Expose preview styles in enlarged dialog and above grid, sync both controls and solid-color picker
- Test synthetic closed panel frame with two enclosed shapes: outside/backing/outline black, interiors take solid color, random mode distinct colors

## Concepts
- raster inlay previews
- flood-fill region detection
- linear light compositing
- lazy loading IntersectionObserver

## Files
- `raster-inlay-previews/SKILL.md`

_Importance: 5 · Confidence: 1_
