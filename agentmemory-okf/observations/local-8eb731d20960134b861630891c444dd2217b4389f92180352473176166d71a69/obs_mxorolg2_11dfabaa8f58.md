---
type: Search
title: Search for asset recolor exceptions
description: Searching asset-recolor.md for specific ID and error patterns
resource: agentmemory://observation/obs_mxorolg2_11dfabaa8f58
tags: ["gold duotone", "asset recoloring", "full-bleed texture", "color management", "search"]
timestamp: 2026-12-15T13:58:32.594869+00:00
source: agentmemory
session_id: local-8eb731d20960134b861630891c444dd2217b4389f92180352473176166d71a69
importance: 5
confidence: 1
---
# Summary

The search identified specific assets that deviate from the expected recoloring behavior. These assets are either full-bleed textures, stock photos, or near-blank images that prevent successful background/foreground separation during the gold duotone process.

## Facts
- Found 22 matches in asset-recolor.md regarding asset recoloring exceptions.
- Identified specific problematic asset IDs: 72, 90, 92, 99, 226.
- Asset 72 (Flow.png) and 90 (resizer.png) are full-bleed textures with no separable background.
- Asset 226 (istockphoto) is a stock photo causing sky/ground to go black in gold duotone.
- Asset 92 is a blank white image; Asset 99 is near-blank with very low contrast.

## Concepts
- gold duotone
- asset recoloring
- full-bleed texture
- color management

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_5d16d3de/asset-recolor.md`

_Importance: 5 · Confidence: 1_
