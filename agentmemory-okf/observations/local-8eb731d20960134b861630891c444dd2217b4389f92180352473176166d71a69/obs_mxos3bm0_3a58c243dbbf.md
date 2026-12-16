---
type: Observation
title: Python Script: Texture Parameter Variant Grid Generator
description: Generating visual comparison sheets for local-contrast parameter tuning
resource: agentmemory://observation/obs_mxos3bm0_3a58c243dbbf
tags: ["separable box blur", "local-contrast texture", "Luminance-based filtering", "LUT (Look-Up Table)", "parameter sweep", "observation"]
timestamp: 2026-12-15T14:09:59.688261+00:00
source: agentmemory
session_id: local-8eb731d20960134b861630891c444dd2217b4389f92180352473176166d71a69
importance: 5
confidence: 1
---
# Summary

A Python script was provided to perform parameter sweeps on local-contrast texture settings. It automates the process of generating visual comparison sheets for different radius, floor, gain, and toe settings to find optimal values for specific asset IDs.

## Facts
- Implements a 3-pass separable box blur to mirror a JavaScript implementation.
- Algorithm calculates texture via |Luminance - Blur| with floor and gain parameters.
- Uses a custom 'goldmap' module for LUT (Look-Up Table) application.
- Outputs a grid/sheet image of variants including black% and gold% statistics.
- Targets specific assets: Flow.png.png (ID 72) and resizer.png.png (ID 90).

## Concepts
- separable box blur
- local-contrast texture
- Luminance-based filtering
- LUT (Look-Up Table)
- parameter sweep

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_5d16d3de/deliverables/goldmap.py`

_Importance: 5 · Confidence: 1_
