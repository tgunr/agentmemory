---
type: file_edit
title: Update SVG font-size calculation in build_card_back.py
description: SVG example text element font sizing on line ~107
resource: agentmemory://observation/obs_mwngnt1t_f2b50f15b82f
tags: ["SVG generation", "font sizing", "Python f-strings", "card back generation", "file_edit"]
timestamp: 2026-11-19T11:22:31.501007+00:00
source: agentmemory
session_id: local-68d89dedaa73e303a49f364cef802baa766a2c98d7e9add9c2076b7d28f27555
importance: 5
confidence: 1
---
# Summary

Patched build_card_back.py to change how the font-size attribute is computed for example text elements in SVG card-back generation. The old conditional expression "base and EXAMPLE_PT" was replaced with a per-row lookup from the sizes list indexed by ROWS.index((label, ex)), formatted to two decimal places. This enables distinct font sizes per row instead of a single shared value.

## Facts
- Modified /Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back/build_card_back.py
- Replaced font-size="{base and EXAMPLE_PT}" with font-size="{sizes[ROWS.index((label, ex))]:.2f}"
- Change uses ROWS list index lookup into sizes list with two-decimal formatting
- Patch applied successfully; lint status ok

## Concepts
- SVG generation
- font sizing
- Python f-strings
- card back generation

## Files
- `/Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back/build_card_back.py`

_Importance: 5 · Confidence: 1_
