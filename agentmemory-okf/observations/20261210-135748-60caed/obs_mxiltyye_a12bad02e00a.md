---
type: CommandRun
title: Checked animal SVG images for near-white alpha fringe
description: Python/Pillow/numpy scan of goose, sheep, and peacock SVGs in memory-animals project
resource: agentmemory://observation/obs_mxiltyye_a12bad02e00a
tags: ["SVG base64 image extraction", "Pillow RGBA alpha channel analysis", "Numpy adjacency/anti-aliasing fringe detection", "memory-animals project", "commandrun"]
timestamp: 2026-12-11T06:28:08.630255+00:00
source: agentmemory
session_id: 20261210_135748_60caed
importance: 3
confidence: 1
---
# Summary

A diagnostic script scanned base64-embedded images inside three animal SVGs to quantify near-white opaque pixels bordering transparency, likely anti-aliasing or export fringe. The results show small fringe counts in all three images with consistent near-white intensity values, providing evidence for or against a fringe-removal/fix workflow.

## Facts
- Command ran in /Volumes/projects/Products/LaserUV/work/Kids/memory-animals and decoded base64-embedded images from animals/goose.svg, animals/sheep.svg, and animals/peacock.svg.
- Fringe defined as opaque pixels with RGB minimum channel above 225 adjacent to transparency; counts were goose 464, sheep 506, and peacock 511 pixels.
- Measured fringe RGB minima ranged from 226 to 237 for all three animals; exit code 0 and no errors.

## Concepts
- SVG base64 image extraction
- Pillow RGBA alpha channel analysis
- Numpy adjacency/anti-aliasing fringe detection
- memory-animals project

## Files
- `/Volumes/projects/Products/LaserUV/work/Kids/memory-animals/animals/goose.svg`
- `/Volumes/projects/Products/LaserUV/work/Kids/memory-animals/animals/sheep.svg`
- `/Volumes/projects/Products/LaserUV/work/Kids/memory-animals/animals/peacock.svg`

_Importance: 3 · Confidence: 1_
