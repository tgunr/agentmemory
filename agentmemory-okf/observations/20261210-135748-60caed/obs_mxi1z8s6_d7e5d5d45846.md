---
type: file_write
title: Created art-sheet-splitting skill file
description: New creative skill for splitting artwork sheets into per-item production files
resource: agentmemory://observation/obs_mxi1z8s6_d7e5d5d45846
tags: ["art sheet splitting", "pixel profile grid detection", "self-contained SVG emission", "print production pipeline", "file_write"]
timestamp: 2026-12-10T21:12:22.326420+00:00
source: agentmemory
session_id: 20261210_135748_60caed
importance: 6
confidence: 1
---
# Summary

Created a new creative skill document describing the full workflow for splitting a sheet of repeated artwork items into individual production SVG files. It encodes geometry extraction from cut files, grid detection via pixel profiles, masking/trimming, canvas fitting, self-contained SVG emission, and verification, plus known pitfalls around screenshot filenames, overlays, resolution, and dependencies.

## Facts
- Skill named "art-sheet-splitting" version 1.0.0, author Hermes Agent, license MIT
- Tags: svg, raster, print, laser, uv-print, production; related skills: svg-cut-screen, dxf-vector-files, project-new
- Procedure: take physical geometry from CUT file (not print art); find grid via pixel column/row profiles with ~4 px grouping; crop, rotate upright (ROTATE_270 = 90 deg CW), mask rounded outline, trim; fit with uniform scale centred with fixed margin; emit self-contained SVG with mm width/height/viewBox and base64 PNG image; verify via XML parse and contact sheet
- Pitfalls: macOS screenshot filenames contain U+202F before AM/PM (use glob/repr); printed names are ground truth for filenames; UI overlays (selection handles) inpaintable only where art lacks that colour; report effective dpi (screenshot ~140-180 dpi at 40% zoom); scipy/cv2 often absent so use deque BFS and multi-source BFS; keep source untouched (rsync, never mv)
- Content was truncated mid-templates section ("templates/tile_svg_s...")

## Concepts
- art sheet splitting
- pixel profile grid detection
- self-contained SVG emission
- print production pipeline

_Importance: 6 · Confidence: 1_
