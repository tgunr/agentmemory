---
type: CommandRun
title: Run dark_share.py analysis
description: Executing image darkness/brightness metrics script
resource: agentmemory://observation/obs_mxoq9cdd_b256dbee40b9
tags: ["image brightness analysis", "pixel distribution", "darkness ratio", "commandrun"]
timestamp: 2026-12-15T13:18:41.377156+00:00
source: agentmemory
session_id: local-80a44513d0079339733563bf12a12be5ee1a4d78c2a530bc505a694485c505d5
importance: 3
confidence: 1
---
# Summary

The user executed a Python script `dark_share.py` within a workspace to analyze the brightness distribution of several PNG files. The results provide a quantitative breakdown of dark vs. lit pixel proportions for baseline and DXF-derived images.

## Facts
- Script `dark_share.py` calculates dark/lit pixel ratios and mean/max values for image files.
- `blank-92.png` is 100% dark (dark=1.000).
- `flow-72.png` is nearly 100% lit (lit=0.997).
- DXF renders show varying dark shares between ~0.34 and ~0.80.

## Concepts
- image brightness analysis
- pixel distribution
- darkness ratio

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_aa4dba71/dark_share.py`

_Importance: 3 · Confidence: 1_
