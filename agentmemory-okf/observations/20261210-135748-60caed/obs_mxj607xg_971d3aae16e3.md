---
type: conversation
title: Viewed art-sheet-splitting skill documentation
description: skill_view returned skill metadata and splitting procedure
resource: agentmemory://observation/obs_mxj607xg_971d3aae16e3
tags: ["art sheet splitting", "SVG production files", "pixel profile grid detection", "data URI embedding", "conversation"]
timestamp: 2026-12-11T15:52:52.516504+00:00
source: agentmemory
session_id: 20261210_135748_60caed
importance: 3
confidence: 1
---
# Summary

The agent retrieved the art-sheet-splitting skill documentation via skill_view. The skill describes how to split a grid of repeated artwork items into per-item production files, including pixel-profile grid detection, canvas fitting, transparent-background SVG emission with data URI images, and verification steps.

## Facts
- Skill name: art-sheet-splitting, version 1.0.0, author Hermes Agent, license MIT
- Tags: svg, raster, print, laser, uv-print, production
- Related skills: svg-cut-screen, dxf-vector-files, project-new
- Procedure: take geometry from CUT file, detect grid via pixel profiles (column/row dark pixel sums), crop/rotate/mask/trim, fit to canvas with uniform scale, emit self-contained SVG with mm width/height/viewBox and base64-embedded PNG image
- Pitfall: macOS screenshot filenames contain U+202F narrow no-break space before AM/PM; use globs or repr(), never retype paths
- Tool call duration: 129ms, status ok, no error

## Concepts
- art sheet splitting
- SVG production files
- pixel profile grid detection
- data URI embedding

_Importance: 3 · Confidence: 1_
