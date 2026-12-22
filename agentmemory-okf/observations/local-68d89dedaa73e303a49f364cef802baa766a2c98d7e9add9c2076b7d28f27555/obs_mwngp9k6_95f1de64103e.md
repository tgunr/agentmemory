---
type: CommandRun
title: Measured PIL font metrics for laser-cutting text at 65 and 649 px
description: Python/PIL script comparing Arial Bold and Arial glyph widths for "LASER CUTTING" and a descriptive line
resource: agentmemory://observation/obs_mwngp9k6_95f1de64103e
tags: ["font metrics", "PIL ImageFont getlength", "em ratio / typographic scaling", "laser cutting text layout", "commandrun"]
timestamp: 2026-11-19T11:23:39.553460+00:00
source: agentmemory
session_id: local-68d89dedaa73e303a49f364cef802baa766a2c98d7e9add9c2076b7d28f27555
importance: 4
confidence: 1
---
# Summary

A terminal script measured rendered text widths with PIL font metrics to size laser-cutting artwork accurately. The results establish scaling relationships (nearly linear em ratios) for bold and regular text, useful for fitting labels and material lists onto cut pieces.

## Facts
- At size 65, Arial Bold "LASER CUTTING" measured 528.0 px wide; at size 649, 5264.0 px wide.
- "M" width in Arial Bold at size 65 was 54.0 px (0.831 em ratio); at size 649 it was 541.0 px (0.834 em ratio).
- Whole descriptive line "hardwood  ·  plywood  ·  MDF  ·  carved panels  ·  signs" in regular Arial measured 1597.0 px at size 65 (24.569 em) and 15941.0 px at size 649 (24.562 em).
- Command ran from /private/tmp using a heredoc with PIL ImageFont, loading /System/Library/Fonts/Supplemental/Arial Bold.ttf and Arial.ttf; exit code 0.
- Execution was flagged as script execution via heredoc and auto-approved by a previously saved 'always' approval.

## Concepts
- font metrics
- PIL ImageFont getlength
- em ratio / typographic scaling
- laser cutting text layout

_Importance: 4 · Confidence: 1_
