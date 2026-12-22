---
type: FileRead
title: Read build_card_back.py lines 41-80
description: Python card-back build script text-measurement module
resource: agentmemory://observation/obs_mwngrpeb_90006a53e6c4
tags: ["PIL ImageFont truetype measurement", "deterministic glyph geometry", "letter-spacing text layout", "font size fitting to column width", "fileread"]
timestamp: 2026-11-19T11:25:33.390255+00:00
source: agentmemory
session_id: local-68d89dedaa73e303a49f364cef802baa766a2c98d7e9add9c2076b7d28f27555
importance: 2
confidence: 1
---
# Summary

Read the middle section of build_card_back.py, which defines font loading, text-width measurement in millimetres, per-glyph run generation with letter-spacing, and a fit() helper that shrinks font size until example text fits the usable column width. The measuring loop then computes label and example widths for each row. This is routine text-layout code for a card generation pipeline.

## Facts
- Read file /Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back/build_card_back.py
- Total lines: 188; shown lines 41-80; file size 8332 bytes; truncated
- Constants MEAS = 400 px/mm used to reduce integer rounding error
- font() loads a truetype font converting pt to measuring pixels
- mm_of() returns advance width of a string in millimetres
- glyph_runs() yields per-glyph (char, x_mm) with deterministic letter-spacing
- fit() shrinks pt in 0.1 steps down to 4.0 until text fits USABLE_EXAMPLE_W
- Main loop iterates ROWS with ROW_Y measuring BOLD labels and REG examples

## Concepts
- PIL ImageFont truetype measurement
- deterministic glyph geometry
- letter-spacing text layout
- font size fitting to column width

## Files
- `/Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back/build_card_back.py`

_Importance: 2 · Confidence: 1_
