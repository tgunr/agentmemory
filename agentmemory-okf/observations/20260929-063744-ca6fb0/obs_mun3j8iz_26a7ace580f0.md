---
type: file_edit
title: Renamed gradient to viridis and --solid-color to --color in SKILL.md
description: Post-tool-call patch applied to dxf-colorize skill documentation
resource: agentmemory://observation/obs_mun3j8iz_26a7ace580f0
tags: ["documentation patch", "CLI flag renaming", "dxf-colorize", "colormap", "file_edit"]
timestamp: 2026-09-29T19:55:38.601060+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 3
confidence: 1
---
# Summary

A documentation patch updated SKILL.md to rename the gradient submode to viridis and rename the --solid-color flag to --color, including corresponding updates to the outline mode description. The change standardizes color-related CLI terminology in the dxf-colorize skill file.

## Facts
- Changed `size` / `gradient` to `size` / `viridis` in the color-mode list
- Renamed CLI flag `--solid-color` to `--color` (default #FF3355) throughout the doc
- Outline section now states lines are overridable with `--color` and DXF keeps "the outline tint as true colors"
- File modified: /Users/davec/.hermes/skills/dxf-colorize/SKILL.md
- Patch applied successfully; lint skipped for .md files

## Concepts
- documentation patch
- CLI flag renaming
- dxf-colorize
- colormap

## Files
- `/Users/davec/.hermes/skills/dxf-colorize/SKILL.md`

_Importance: 3 · Confidence: 1_
