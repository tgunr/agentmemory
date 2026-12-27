---
type: discovery
title: Retrieved art-sheet-splitting skill documentation
description: skill_view returned content for art-sheet-splitting v1.0.0
resource: agentmemory://observation/obs_mxilw3xu_6d2e5d717505
tags: ["art sheet splitting", "pixel profile grid detection", "self-contained SVG", "U+202F narrow no-break space macOS filenames", "PIL image processing", "discovery"]
timestamp: 2026-12-11T06:29:48.402935+00:00
source: agentmemory
session_id: 20261210_135748_60caed
importance: 3
confidence: 1
---
# Summary

The skill_view tool returned the full documentation for art-sheet-splitting. It defines a production workflow for splitting artwork sheets into per-item files, using pixel-profile grid detection, border masking, canvas fitting, and self-contained SVG emission with verification. Notable pitfalls include macOS narrow no-break spaces in screenshot filenames and relying on printed names as ground truth for crop bounds.

## Facts
- Skill: art-sheet-splitting, version 1.0.0, author Hermes Agent, license MIT
- Tags: svg, raster, print, laser, uv-print, production
- Related skills: svg-cut-screen, dxf-vector-files, project-new
- Workflow: take geometry from CUT file, find grid via pixel-profile column/row runs, crop/rotate/mask/trim, uniform-scale fit to target canvas, emit self-contained SVG with mm viewBox and base64-embedded PNG
- Verification: parse each SVG as XML, assert declared mm size, build contact sheet checked against printed names
- Pitfall: macOS screenshot filenames contain U+202F narrow no-break space before AM/PM; typed paths fail, use globs or repr()
- Printed names inside item borders are ground truth for filenames and crop-bound verification

## Concepts
- art sheet splitting
- pixel profile grid detection
- self-contained SVG
- U+202F narrow no-break space macOS filenames
- PIL image processing

_Importance: 3 · Confidence: 1_
