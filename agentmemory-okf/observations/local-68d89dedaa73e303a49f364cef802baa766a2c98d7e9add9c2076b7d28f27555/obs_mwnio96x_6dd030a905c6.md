---
type: file_edit
title: Added P3 conveyor feeder specs to xTool IR reference
description: Patched references/xtool-p3-ir.md with conveyor feeder specifications
resource: agentmemory://observation/obs_mwnio96x_6dd030a905c6
tags: ["xTool P3", "conveyor feeder", "CO2 laser", "laser engraving", "IR module", "file_edit"]
timestamp: 2026-11-19T12:18:51.655118+00:00
source: agentmemory
session_id: local-68d89dedaa73e303a49f364cef802baa766a2c98d7e9add9c2076b7d28f27555
importance: 5
confidence: 1
---
# Summary

The skill_manage tool patched references/xtool-p3-ir.md to add detailed specifications for the xTool P3 automatic conveyor feeder, including dimensions, speed, weight limits, and compatibility notes. The section warns that the 5W IR module cannot use the conveyor and clarifies that "610 × ∞" marketing refers to continuous passthrough tiling rather than unlimited single designs.

## Facts
- Patched references/xtool-p3-ir.md to insert "Automatic conveyor feeder (P3) — CO₂ only" section before the 5W IR module section
- Conveyor max material width is 610 mm, narrower than the 915 mm bed; min width 101.6 mm / min thickness 3 mm
- Max thickness: 26 mm wood, 20 mm acrylic; max weight 16 kg; standard length 1,500 mm placeable / 1,300 mm processable
- Extendable to 5,000 mm with 7 rail sets; speed 200 mm/s (160 mm/s loaded) vs 1,200 mm/s fixed bed; tail-end waste 200 mm
- Per-pass processed window is 610 × 458 mm, tiled along length; 4 × 8 ft sheet does not fit (1,219 mm > 610 mm)
- 5W IR module cannot use the conveyor feeder, so no metal passes through it; marketing "610 × ∞" is continuous passthrough, not a single registered design

## Concepts
- xTool P3
- conveyor feeder
- CO2 laser
- laser engraving
- IR module

## Files
- `references/xtool-p3-ir.md`

_Importance: 5 · Confidence: 1_
