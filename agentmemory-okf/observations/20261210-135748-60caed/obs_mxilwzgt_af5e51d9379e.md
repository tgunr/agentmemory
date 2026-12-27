---
type: file_write
title: Print-layer production reference written
description: skill_manage wrote references/print-layer-production.md (art-sheet-splitting)
resource: agentmemory://observation/obs_mxilwzgt_af5e51d9379e
tags: ["print production", "SVG", "PNG", "dpi raster settings", "artwork panels", "dieline", "font sizing", "data URI base64", "file_write"]
timestamp: 2026-12-11T06:30:29.261092+00:00
source: agentmemory
session_id: 20261210_135748_60caed
importance: 5
confidence: 1
---
# Summary

A reference guide for producing print layers from split artwork was created via the art-sheet-splitting skill. It specifies sizing from dieline SVGs, 300 dpi raster workflow with self-contained SVG wrappers, palette extraction, machine font management, layout hierarchy, per-panel file organization, and delivery of generator scripts alongside outputs. This matters because it standardizes how physical product print files are generated and proofed.

## Facts
- File references/print-layer-production.md was written via skill_manage operation name "art-sheet-splitting"; tool output confirms success with 1 operation applied
- Task ID: 03f62a82-b8b6-437b-9887-bec0b747a205; duration 143 ms; no error
- Document covers print layers for physical products: box panels, tile tops, labels; cut file is separate and already exists
- Panel size must come from cut/dieline SVG width/height in mm, not graphics or mockups
- Raster at 300 dpi: px = mm * 300 / 25.4, save PNG with dpi=(300,300); wrap PNG in self-contained SVG with mm width/height and viewBox using base64 data URI
- Palette sampled as dominant exact RGB tuples from user's existing graphic; reuse same red/teal/green across panels
- Type faces listed for macOS Supplementals: Brush Script, DIN Condensed Bold, Bradley Hand Bold, Snell Roundhand, Chalkboard; binary-search font size to target width fraction; character-by-character drawing for condensed all-caps tracking
- Layout hierarchy: title > tagline > rules with divider; frame with clearance; vertical balance; one file per panel (top, long sides, short sides)
- Deliver generator script next to outputs (make_box_top.py); commit PNG + SVG + script together; proof at 100%

## Concepts
- print production
- SVG
- PNG
- dpi raster settings
- artwork panels
- dieline
- font sizing
- data URI base64
- color palette
- layout hierarchy

## Files
- `references/print-layer-production.md`

_Importance: 5 · Confidence: 1_
