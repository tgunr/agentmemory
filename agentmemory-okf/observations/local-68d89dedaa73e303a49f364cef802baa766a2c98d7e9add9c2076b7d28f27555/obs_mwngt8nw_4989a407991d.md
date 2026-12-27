---
type: FileRead
title: Read card-back build script (SVG + PNG generation)
description: build_card_back.py lines 81-153
resource: agentmemory://observation/obs_mwngt8nw_4989a407991d
tags: ["SVG generation", "PIL ImageDraw", "glyph-by-glyph text rendering", "letter-spacing", "PNG proof", "fileread"]
timestamp: 2026-11-19T11:26:45.012341+00:00
source: agentmemory
session_id: local-68d89dedaa73e303a49f364cef802baa766a2c98d7e9add9c2076b7d28f27555
importance: 4
confidence: 1
---
# Summary

The observation captures the output-generation section of build_card_back.py. It builds an SVG with per-glyph positioned text elements, writes the SVG file, then renders a high-resolution PNG proof using the same layout metrics. This shows how the card back design is produced for engraving and visual proofing.

## Facts
- Script generates an SVG card back design at 88.9x50.8mm for black anodized aluminum engraving
- SVG output is written to card-back-88.9x50.8.svg in the OUT directory
- PNG proof is rendered at 600 DPI using PIL ImageDraw with a dark background and light text
- Text is drawn glyph-by-glyph with letter-spacing in both SVG and PNG to prevent geometry reflow
- A report prints label/example width ratios, column-fill percentages, and used example sizes

## Concepts
- SVG generation
- PIL ImageDraw
- glyph-by-glyph text rendering
- letter-spacing
- PNG proof

## Files
- `/Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back/build_card_back.py`

_Importance: 4 · Confidence: 1_
