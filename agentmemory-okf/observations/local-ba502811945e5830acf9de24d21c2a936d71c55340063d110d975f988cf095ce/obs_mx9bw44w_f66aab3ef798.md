---
type: FileRead
title: Read raster-inlay-previews skill view JSON
description: Hermes cache skill file for monochrome raster inlay preview generation
resource: agentmemory://observation/obs_mx9bw44w_f66aab3ef798
tags: ["raster inlay previews", "four-connected components flood fill", "8-connectivity ink labeling", "adjacency graph BFS", "even-odd material convention", "contrast-relative line threshold", "fileread"]
timestamp: 2026-12-04T18:39:56.912171+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 3
confidence: 1
---
# Summary

A skill view JSON was read from the Hermes pruned cache, containing SKILL.md content for the raster-inlay-previews skill. The document details algorithms for compositing monochrome raster previews into visual inlay simulations, including connected-component analysis, graph-based region classification, and fallback heuristics when material vs inlay regions are ambiguous. This matters because it encodes domain-specific image processing logic used for inlay preview generation.

## Facts
- Tool: read_file; path: ~/.hermes/cache/pruned/local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce_20261204T182619Z_skill_view_05fdfa11.json
- Skill name: raster-inlay-previews; path: raster-inlay-previews/SKILL.md; skill dir: /Users/davec/.hermes/skills/raster-inlay-previews
- Version 1.0.0 by Hermes Agent, MIT license; tags: canvas, preview, raster, inlay; related skill: visual-design
- Readiness status: available; setup needed: false; setup skipped: false; success: true
- Content covers visual-only inlay simulations from cached monochrome PNGs: four-connected flood fill excluding edge/tiny regions, 8-connectivity ink labeling with 4-neighbor adjacency graph BFS from exterior light, even-odd material convention for backing vs inlay regions
- Content warns against assuming manufacturing correctness, subpixel rasterization issues, edge feathering limits, contrast-relative line thresholds for antialiased strokes, and validation against source DXFs

## Concepts
- raster inlay previews
- four-connected components flood fill
- 8-connectivity ink labeling
- adjacency graph BFS
- even-odd material convention
- contrast-relative line threshold

## Files
- `~/.hermes/cache/pruned/local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce_20261204T182619Z_skill_view_05fdfa11.json`
- `/Users/davec/.hermes/skills/raster-inlay-previews/SKILL.md`

_Importance: 3 · Confidence: 1_
