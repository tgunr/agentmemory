---
type: Search
title: Search design index.php for inlay preview logic
description: Pattern quantile|inlay|random limited to 35 matches in /Volumes/alpha/sites/cc/designs/index.php
resource: agentmemory://observation/obs_mx9f4adv_efacfa051ea3
tags: ["inlay preview", "random inlay variation", "design preview rendering", "JavaScript DOM controls", "region detection", "search"]
timestamp: 2026-12-04T20:10:17.107711+00:00
source: agentmemory
session_id: 20261204_141004_a2547f
importance: 3
confidence: 1
---
# Summary

The search inspected /Volumes/alpha/sites/cc/designs/index.php for quantile, inlay, and random terms. It found UI controls and JavaScript for solid and random inlay previews, region detection, rendering, and fallback behavior. This is useful for understanding and later modifying how approximate inlay previews are generated.

## Facts
- search_files with pattern quantile|inlay|random and limit 35 on /Volumes/alpha/sites/cc/designs/index.php returned total_count 34; output was truncated after part of the matches.
- The file describes designs as view-only with gold and colored inlay previews around line 168.
- Preview controls include radio buttons named grid-style with data-preview-mode values solid and random at lines 209-210, matching options at line 215, and dialog-style solid/random radios at lines 268-269.
- A hidden select id=inlayColor exists at line 220, and line 226 preview note says inlay previews are approximate: the design stays black over detected colored inlays, random previews may blend colors within one area, some open or ambiguous designs remain original, and details should be confirmed before ordering.
- JavaScript has variables for mode/previewMode and color/inlayColor, cards, revision=0, and randomVariation=0; addColorChoices is called for grid-inlay-color and dialog-inlay-color at lines 315-338.
- Inlay region logic treats the exterior as depth 0, colors the panel inlay field at depth 2 and nested inlays at 6, 10, etc., and leaves the design black at 4, 8, etc.; it selects inlays where wd[r.id] is at least 2 and divisible by 4, throws Error('No enclosed inlays detected') when none exist, and returns labels, ids, regions, regionCount, and exterior around lines 368-434.
- Rendering shows the black design over colored inlay areas; low-contrast solid or random styles call findInlayRegions, randomVariation increments the seed, and random selection special-cases regions whose area is at least 40 percent of totalInlay around lines 470-523.
- Preview assignment uses image.src=render(src,mode.value,color.value) with status text, and a catch fallback sets image.src to card.dataset.thumb with an original shown preview unavailable message around lines 561-562.

## Concepts
- inlay preview
- random inlay variation
- design preview rendering
- JavaScript DOM controls
- region detection

## Files
- `/Volumes/alpha/sites/cc/designs/index.php`

_Importance: 3 · Confidence: 1_
