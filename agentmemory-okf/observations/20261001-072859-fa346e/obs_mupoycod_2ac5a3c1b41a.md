---
type: CommandRun
title: Grep for fill rule / hole handling in SvgShapeProvider.cpp
description: Searched for fill_rule, evenodd, NSVG_FILL, hole keywords
resource: agentmemory://observation/obs_mupoycod_2ac5a3c1b41a
tags: ["SVG fill rule", "hole detection", "even-odd fill", "commandrun"]
timestamp: 2026-10-01T15:30:48.106834+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 4
confidence: 1
---
# Summary

The grep found no occurrences of fill_rule, evenodd, NSVG_FILL, or hole in SvgShapeProvider.cpp. This suggests the SVG shape provider does not currently handle fill rules or hole detection explicitly, which may be relevant to a bug involving SVG holes not being rendered/preserved.

## Facts
- Command: grep -n 'fill_rule\|evenodd\|NSVG_FILL\|hole' src/slic3r-shared/src/Slic3r/Biz/Emboss/SvgShapeProvider.cpp | head -20
- Result: no matching lines found (empty output)
- Exit code: 0 (head succeeded)

## Concepts
- SVG fill rule
- hole detection
- even-odd fill

## Files
- `src/slic3r-shared/src/Slic3r/Biz/Emboss/SvgShapeProvider.cpp`

_Importance: 4 · Confidence: 1_
