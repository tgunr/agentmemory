---
type: file_edit
title: Renamed --solid-color option to --color in dxf-colorize help text
description: Tool usage patch on /Users/davec/usr/bin/dxf-colorize
resource: agentmemory://observation/obs_mun3ikmu_bb66b13f8115
tags: ["CLI option rename", "DXF colorization", "help text documentation", "file_edit"]
timestamp: 2026-09-29T19:55:07.635367+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 4
confidence: 1
---
# Summary

The --solid-color CLI option help text was renamed to --color with expanded description covering both solid fill color and outline line tint, default #FF3355. This unifies the color option across modes in the dxf-colorize DXF colorization tool.

## Facts
- Replaced "--solid-color HEX solid mode: single hex color (default: #FF3355)" with "--color HEX single color for modes that take one (solid: fill color, default #FF3355; outline: line tint)"
- File modified: /Users/davec/usr/bin/dxf-colorize
- Patch applied successfully; lint skipped (no linter for file type)

## Concepts
- CLI option rename
- DXF colorization
- help text documentation

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 4 · Confidence: 1_
