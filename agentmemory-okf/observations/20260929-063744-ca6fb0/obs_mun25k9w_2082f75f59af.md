---
type: file_edit
title: Add show_color_names function to dxf-colorize
description: Inserted utility for listing palette and CSS color names
resource: agentmemory://observation/obs_mun25k9w_2082f75f59af
tags: ["color palette", "CSS4 colors", "matplotlib.colors", "ANSI terminal colors", "dxf-colorize", "file_edit"]
timestamp: 2026-09-29T19:17:01.026190+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 5
confidence: 1
---
# Summary

A patch inserted a new show_color_names function into dxf-colorize, placed right after the outline color constants. The function lets users inspect the built-in palette or enumerate all CSS4 color names accepted by --palette, --ramp-colors, and --solid-color, rendering ANSI color swatches and nearest-name matches via matplotlib.colors. This is a feature addition, not an architectural change.

## Facts
- Modified /Users/davec/usr/bin/dxf-colorize via patch
- Added show_color_names(which='palette') function after the color constants block (RAMP_DEFAULT_STOPS, CYAN_OUTLINE, OUTLINE_BG, OUTLINE_DOMINANT_STOP)
- Function supports 'palette' mode (lists DEFAULT_PALETTE entries with nearest CSS name) and 'all' mode (lists all matplotlib CSS4_COLORS)
- Uses ANSI escape codes (\033[48;2;r;g;bm) to render color swatches in terminal
- imports matplotlib.colors as mc locally inside the function
- Patch applied successfully; lint skipped (no linter for this file type)

## Concepts
- color palette
- CSS4 colors
- matplotlib.colors
- ANSI terminal colors
- dxf-colorize

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 5 · Confidence: 1_
