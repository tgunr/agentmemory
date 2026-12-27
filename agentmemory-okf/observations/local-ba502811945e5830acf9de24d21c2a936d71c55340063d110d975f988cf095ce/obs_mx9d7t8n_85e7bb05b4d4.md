---
type: CommandRun
title: Search for gold/inlay rendering code in index.php
description: search_files matched 68 occurrences across design JavaScript
resource: agentmemory://observation/obs_mx9d7t8n_85e7bb05b4d4
tags: ["image inlay detection", "gold color LUT", "gamma correction", "JavaScript image processing", "canvas pixel analysis", "commandrun"]
timestamp: 2026-12-04T19:17:02.279510+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

A file search located 68 matches for gold/inlay rendering patterns in index.php, surfacing the palette definition, gamma-correct gold lookup table, and findInlayRegions topology algorithm used for design preview. This confirms the client-side image processing pipeline that converts scanned inlay artwork into colorized regions.

## Facts
- Tool: search_files, status ok, duration 1681ms
- Searched path: /Volumes/alpha/sites/cc/designs/index.php
- Patterns: palette=|goldLut|goldGain|adjustedInk|findInlayRegions|inlayRegions.ids|var codes|seed|style==='gold'
- Total match count: 68
- Key code: palette array of 14 hex colors at line 335; rgb(), toLinear(), toSrgb() helpers
- goldLut built as Uint8Array(256*3) from gold RGB [212,175,55] with linear-light compositing
- findInlayRegions(light,w,h,queue) detects alternating white/black topology depths
- goldGain and lowContrast logic adjusts faint linework detection; style checks for 'solid'/'random'/'gold'

## Concepts
- image inlay detection
- gold color LUT
- gamma correction
- JavaScript image processing
- canvas pixel analysis

## Files
- `/Volumes/alpha/sites/cc/designs/index.php`

_Importance: 5 · Confidence: 1_
