---
type: Observation
title: QA Script for Gold Mapping Metrics
description: Visual and numeric verification of gold mapping results
resource: agentmemory://observation/obs_mxoo8j19_03eb2ba858af
tags: ["visual QA", "image metrics", "luminance analysis", "gold mapping", "observation"]
timestamp: 2026-12-15T12:22:04.125261+00:00
source: agentmemory
session_id: local-30c0597e60df8914891400c1d58750ddbd3c476e3c4a3dc6d0dc97d8f337fcd8
importance: 5
confidence: 1
---
# Summary

The user provided a Python script designed to perform quality assurance on a "gold mapping" process. It validates the accuracy of generated mappings by checking luminance metrics (ensuring corners are black) and visual consistency across different design categories.

## Facts
- Analyzes 227 thumbnails for visual and numeric QA.
- Calculates corner luminance, lit-pixel coverage, and luminance percentiles (ink50, ink90).
- Groups designs into audit classes: C, D, L, and A based on ID sets.
- Generates pair sheets (original vs gold) and a final metrics JSON file.

## Concepts
- visual QA
- image metrics
- luminance analysis
- gold mapping

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_5d16d3de/audit/inventory_raw.json`
- `/Users/davec/.hermes/kanban/workspaces/t_5d16d3de/work/final_metrics.json`

_Importance: 5 · Confidence: 1_
