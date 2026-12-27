---
type: FileRead
title: Viewed art-sheet-splitting skill template
description: skill_view returned templates/tile_svg_split.py content
resource: agentmemory://observation/obs_mxilx25t_2b7e6e1de06b
tags: ["Python image processing", "SVG artwork splitting", "tile sheet cropping", "fileread"]
timestamp: 2026-12-11T06:30:32.753329+00:00
source: agentmemory
session_id: 20261210_135748_60caed
importance: 3
confidence: 1
---
# Summary

A skill_view call retrieved the contents of templates/tile_svg_split.py, a Python utility for splitting a printed artwork sheet into per-item SVG files. The script uses PIL and numpy to crop grid cells, trim whitespace, apply rounded-rectangle masks, and detect UI selection handles via blue color blobs. Configuration specifies a 4x6 tile grid with animal names and 40x62.3 mm output dimensions.

## Facts
- Tool skill_view read templates/tile_svg_split.py with name art-sheet-splitting
- Script splits artwork sheets into per-item machine-sized SVG files
- Config: SRC=print-tops.png, OUT=items, TILE_W=40.0mm, TILE_H=62.3mm, ROTATE=90
- COLS and ROWS define pixel spans for a 4x6 grid of tiles
- NAMES lists animal names row-major: hen, pheasant, peacock, goose, turkey, duck, owl, ram, horse, rabbit, hedgehog, llama, donkey, cat, bull, buffalo, pig, dog, goat, rooster, cow, bee, sheep, chick
- MARKER_TILES = {bull, goat} carry blue/white UI selection handles
- Functions include masked(), trim(), _blue_mask(), _blob_centers()
- Tool call succeeded with status ok and duration 96ms

## Concepts
- Python image processing
- SVG artwork splitting
- tile sheet cropping

## Files
- `templates/tile_svg_split.py`

_Importance: 3 · Confidence: 1_
