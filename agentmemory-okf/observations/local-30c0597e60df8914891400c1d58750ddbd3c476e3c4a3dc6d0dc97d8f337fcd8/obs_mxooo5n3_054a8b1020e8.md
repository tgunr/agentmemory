---
type: Observation
title: Gold mapping acceptance check script
description: Script to validate gold map rendering quality via numeric metrics
resource: agentmemory://observation/obs_mxooo5n3_054a8b1020e8
tags: ["image quality metrics", "Pearson correlation", "luminance analysis", "gold mapping", "data validation", "observation"]
timestamp: 2026-12-15T12:34:13.263619+00:00
source: agentmemory
session_id: local-30c0597e60df8914891400c1d58750ddbd3c476e3c4a3dc6d0dc97d8f337fcd8
importance: 5
confidence: 1
---
# Summary

The user provided a Python script designed to perform automated quality assurance on "gold mapping" assets. It processes image thumbnails from an inventory, computes several geometric and luminance-based metrics to ensure grounds are black and artwork is visible, and aggregates statistics by design class.

## Facts
- The script calculates ground median luminance (should be ~0), artwork median luminance, artwork darkness ratio, and Pearson correlation with edge strength.
- It categorizes designs into classes C, D, L, and A based on hardcoded ID sets.
- Results are exported to both CSV (acceptance.csv) and JSON (acceptance.json) formats.
- Uses the `goldmap` library to render and analyze the gold maps.

## Concepts
- image quality metrics
- Pearson correlation
- luminance analysis
- gold mapping
- data validation

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_5d16d3de/audit/inventory_raw.json`
- `/Users/davec/.hermes/kanban/workspaces/t_5d16d3de/work/acceptance.csv`
- `/Users/davec/.hermes/kanban/workspaces/t_5d16d3de/work/acceptance.json`

_Importance: 5 · Confidence: 1_
