---
type: file_edit
title: Added STL reverse-engineering reference to OpenSCAD skill
description: Updated the OpenSCAD CAD skill reference list with verified binary STL measurement guidance
resource: agentmemory://observation/obs_mtaeg1xx_b89ebfe1dbad
tags: ["OpenSCAD", "STL reverse engineering", "binary STL measurement", "helical threads", "Gridfinity", "CAD skill documentation", "file_edit"]
timestamp: 2026-08-26T18:00:23.247603+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 5
confidence: 1
---
# Summary

The patch appended a new reference bullet to the OpenSCAD skill's reference list, documenting how to measure and reuse STL geometry. It preserves the preceding Gridfinity placement-compensation and tab-explicit notes while adding practical STL reverse-engineering guidance for avoiding guessed thread pitch.

## Facts
- Patched /Users/davec/.hermes/skills/software-development/openscad-cad/SKILL.md to add a bullet for references/stl-reverse-engineering.md.
- The new bullet describes measuring a binary STL: world-coordinate centering, true-axis determination via bbox center, percentile wall split, internal-thread detection, and a watertight OpenSCAD helical-thread recipe.
- It advises reusing the original thread to avoid guessing pitch.
- Adjacent context notes references/gridfinity-tab-explicit.md is a verified explicit tab+scoop implementation replacing opaque snap_to_edge/_compartment_tab, with distinct midX for Left/Center/Right and front-wall-only geometry with no back-wall ledge.
- Another adjacent note covers references/openscad-textmetrics-cup-abort.md: the cup renders as only a lip in the GUI due to experimental textmetrics and a missing-arg undefined, with exact fixes and a no-flag verification recipe.

## Concepts
- OpenSCAD
- STL reverse engineering
- binary STL measurement
- helical threads
- Gridfinity
- CAD skill documentation

## Files
- `/Users/davec/.hermes/skills/software-development/openscad-cad/SKILL.md`

_Importance: 5 · Confidence: 1_
