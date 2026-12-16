---
type: discovery
title: Vision analysis of adaptive local-contrast gold variants
description: Parameter sweep evaluation for marbled texture rendering
resource: agentmemory://observation/obs_mxos7mdh_8fcf9e8fa26c
tags: ["local-contrast", "parameter sweep", "percentile floor", "figure-ground separation", "texture rendering", "discovery"]
timestamp: 2026-12-15T14:13:20.261143+00:00
source: agentmemory
session_id: local-8eb731d20960134b861630891c444dd2217b4389f92180352473176166d71a69
importance: 5
confidence: 1
---
# Summary

A vision analysis was performed on a grid of texture variants to determine which local-contrast settings best represent a "gold on black" marbled artwork. The analysis concluded that the p40 percentile floor family is superior to p50, specifically recommending the r12 p40 setting for its balance of detail and coverage.

## Facts
- The image is a parameter sweep of eight panels testing local-contrast gold variants for a marbled texture.
- Parameters identified (inferred): r (radius), p (percentile floor), b (black level), g (gain).
- The "current" version is a muddy monochrome gold wash without a black ground.
- The p40 family (p=40) maintains detail by inverting the texture into gold linework on a black background.
- The p50 family (p=50) fails by merging gold regions into broad masses, losing detail.
- Recommended variant: `r12 p40 b41.6 g545` (balances gold coverage with detail retention).

## Concepts
- local-contrast
- parameter sweep
- percentile floor
- figure-ground separation
- texture rendering

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_49098b7d/work/adaptive_72.png`

_Importance: 5 · Confidence: 1_
