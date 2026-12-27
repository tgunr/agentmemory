---
type: Observation
title: Art sheet splitting skill documentation viewed
description: skill_view for art-sheet-splitting v1.0.0 by Hermes Agent
resource: agentmemory://observation/obs_mxincvxy_cde982ab7bd6
tags: ["art sheet splitting", "pixel profile grid detection", "self-contained SVG with data URI", "print production workflow", "observation"]
timestamp: 2026-12-11T07:10:50.806870+00:00
source: agentmemory
session_id: 20261210_135748_60caed
importance: 4
confidence: 1
---
# Summary

The agent retrieved the art-sheet-splitting skill documentation through a skill_view tool call. The skill describes a production workflow for dividing artwork sheets into individual item files, using cut-file geometry as ground truth, pixel-profile grid detection, and emitting self-contained SVGs with transparent backgrounds and embedded raster data.

## Facts
- Tool skill_view invoked for skill name: art-sheet-splitting
- Skill version 1.0.0, author Hermes Agent, license MIT
- Tags: svg, raster, print, laser, uv-print, production
- Related skills: svg-cut-screen, dxf-vector-files, project-new
- Purpose: split artwork sheets into per-item production files on exact physical canvas
- Geometry taken from CUT file, not print art; raster apparent aspect is unreliable
- Grid detected via pixel profiles: threshold dark pixels, sum per column/row, group runs > ~4 px apart
- Output: self-contained SVG with width/height in mm, viewBox in mm, base64-embedded PNG image
- Background left transparent; no white rect added; key out outer white and feather 1-2 px rim
- Pitfall: macOS screenshot filenames may contain U+202F narrow no-break space before AM/PM
- Printed names are ground truth for filenames; missing names indicate wrong crop bounds

## Concepts
- art sheet splitting
- pixel profile grid detection
- self-contained SVG with data URI
- print production workflow

_Importance: 4 · Confidence: 1_
