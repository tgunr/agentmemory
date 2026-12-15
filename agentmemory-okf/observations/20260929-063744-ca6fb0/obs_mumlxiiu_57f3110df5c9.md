---
type: discovery
title: Skill Discovery: dxf-colorize
description: Details of the dxf-colorize tool for DXF manipulation
resource: agentmemory://observation/obs_mumlxiiu_57f3110df5c9
tags: ["DXF colorization", "UV printing", "CAD geometry", "adjacency-aware coloring", "golden-angle hues", "solid hatch fills", "discovery"]
timestamp: 2026-09-29T11:42:51.651967+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 5
confidence: 1
---
# Summary

The user discovered the 'dxf-colorize' skill, which provides a CLI for non-destructively colorizing DXF files. This is particularly useful for UV printing and pen plotting, offering advanced modes like palette cycling with adjacency-aware coloring.

## Facts
- Tool name: dxf-colorize
- CLI Location: /Users/davec/usr/bin/dxf-colorize (symlinked to ~/bin/dxf-colorize)
- Dependencies: Python 3, ezdxf, matplotlib, numpy, pillow
- Primary function: Colorizes DXF shapes per-entity for UV printing, plotting, or CAD viewing
- Modes: unique (golden-angle hues), palette (fixed colors with adjacency logic), size, gradient, random
- Outputs: _colorized.dxf, _print.png, _print.pdf, _preview.png
- Adjacency logic: Uses outline-distance (KD-tree) rather than raster-mask overlap to avoid errors with nested shapes

## Concepts
- DXF colorization
- UV printing
- CAD geometry
- adjacency-aware coloring
- golden-angle hues
- solid hatch fills

## Files
- `/Users/davec/.hermes/skills/dxf-colorize/SKILL.md`

_Importance: 5 · Confidence: 1_
