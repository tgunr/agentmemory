---
type: Search
title: Search designs/index.php for gold/luminance/gray terms
description: Case-insensitive regex search of the design gallery PHP template, 97 matches found
resource: agentmemory://observation/obs_mx9d85oa_1de67de71229
tags: ["preview mode UI", "inlay color picker", "PHP template", "regex file search", "search"]
timestamp: 2026-12-04T19:17:18.394444+00:00
source: agentmemory
session_id: 20261204_131702_e56544
importance: 2
confidence: 1
---
# Summary

A search for gold, luminance, linear, gray, and greyscale terms in the design gallery template returned 97 matches. The results reveal preview-mode radio groups and an inlay color picker that define how design grids and dialogs are rendered. This matters for any later change to preview styling, color handling, or grayscale rendering.

## Facts
- search_files queried /Volumes/alpha/sites/cc/designs/index.php with case-insensitive pattern (gold|luminance|linear|gray|greyscale), limit 90 and context 3
- Total matches: 97 across the file
- Preview style radio controls use data-preview-mode with values original (Black on white), gold (Gold on black), solid (Solid inlay), and random (Random inlay), named grid-style on the page and dialog-style inside the dialog
- An inlay color picker exists in fieldset id=colorControl with span id=gridColorName, color options container id=gridColorOptions, and hidden select id=inlayColor; options include hex colors from #ff0000 (Red) through #a0522d (Brown), e.g. #ff8000, #ffff00, #80ff00, #00c000, #00c080, #00ffff, #0080ff, #0000ff, #8000ff, #ff00ff, #ff80b0
- Page copy describes designs as view-only collections with black-and-white, gold, and colored inlay previews; users note a design name and request a quote since pricing depends on size and complexity

## Concepts
- preview mode UI
- inlay color picker
- PHP template
- regex file search

## Files
- `/Volumes/alpha/sites/cc/designs/index.php`

_Importance: 2 · Confidence: 1_
