---
type: Observation
title: Raster inlay preview skill loaded
description: skill_view returned raster-inlay-previews guidance for visual-only inlay simulations.
resource: agentmemory://observation/obs_mx9avduu_e35d167cefac
tags: ["raster inlay previews", "monochrome PNG processing", "flood-fill components", "8-connectivity ink labeling", "even-odd material convention", "browser topology graph", "SVG antialiasing", "linear-light compositing", "observation"]
timestamp: 2026-12-04T18:11:23.238446+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 6
confidence: 1
---
# Summary

Loaded the raster-inlay-previews skill, which defines visual-only approximate raster inlay previews from cached monochrome PNGs. It provides a heuristic flood-fill approach plus a stronger browser topology method for separating backing and inlay, with warnings about rasterization gaps and manufacturing uncertainty. This guidance should inform implementation, validation, and fallback behavior for inlay preview rendering.

## Facts
- The raster-inlay-previews skill, version 1.0.0 by Hermes Agent under MIT, is tagged canvas, preview, raster, and inlay, with visual-design as a related skill.
- Use it for visual-only inlay simulations built from cached monochrome raster previews, not for CAD topology or manufacturing specifications.
- Process cached monochrome PNGs at natural dimensions; composite transparency onto white; reject materially colored or oversized inputs; retain the original on failure.
- For solid and random panel-inlay previews, keep panel backing and design linework black, color only inlay areas with antialiased edges against black, and keep gold-on-black line art as a separate view.
- Flood-fill light pixels using four-connected components, excluding edge-connected and tiny regions, but do not treat every enclosed component as inlay because a closed outer frame also encloses panel backing.
- A dominant frame-spanning region containing smaller regions can be treated as backing, but this is a heuristic requiring validation against source and reference; fall back or flag uncertainty when material and inlay cannot be distinguished.
- Raster regions are visual guesses, not CAD topology or manufacturing specs; open strokes can make regions disappear.
- A stronger browser-only topology test labels ink with 8-connectivity, builds a 4-neighbor adjacency graph with 4-connected light labels, and BFS from exterior light; under an even-odd material convention, treat the unique credible spanning light region at distance 2 as backing, color distance 4, 8, and so on, and leave distance 6, 10, and so on black.
- Fall back on edge-clipped ink, multiple or split backgrounds, or no inlays; this approach handles irregular silhouettes and nested islands, but never exclude a region by area alone because valid inlays can be very large.
- A one-pixel gap can silently merge an inlay into backing even when the graph reports high confidence; closed paths can self-intersect or lose subpixel regions when rasterized, and geometry may not encode which areas are physical inlay.
- Compare with source DXFs and user-confirmed examples, expose manual region corrections, avoid claiming manufacturing correctness, and restrict edge feathering so it cannot visibly bleed into neighboring material.
- For sparse mostly white images whose antialiased strokes never reach dark gray, use a contrast-relative line threshold for region detection so subpixel SVG strokes do not vanish and the inlay view does not fall back unnecessarily; gate the adjustment on image statistics so broad gray backgrounds are not promoted to linework, and compare representative output against normal-contrast designs.
- Composite gold-on-black strokes in linear light rather than multiplying sRGB channels, because multiplication makes antialiased strokes dim; gently boost only demonstrably faint, sparse linework, and verify white, black, midtone, transparent, and low-contrast SVG pixels.
- Give each region a deterministic varied palette color with a separate solid-color choice, provide a visible approximation warning and per-image original-fallback status, process images lazily near the viewport, invalidate asynchronous results on each style change, and synchronize the enlarged view with the currently rendered thumbnail.

## Concepts
- raster inlay previews
- monochrome PNG processing
- flood-fill components
- 8-connectivity ink labeling
- even-odd material convention
- browser topology graph
- SVG antialiasing
- linear-light compositing
- visual approximation warnings

_Importance: 6 · Confidence: 1_
