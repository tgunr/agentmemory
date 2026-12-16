---
type: file_write
title: Create dark_share.py for luminance analysis
description: Writing a script to compare image luminance distributions against gold renders
resource: agentmemory://observation/obs_mxoq975e_c88685149eaa
tags: ["luminance analysis", "image statistics", "gold render comparison", "Python sys.path manipulation", "file_write"]
timestamp: 2026-12-15T13:18:34.610662+00:00
source: agentmemory
session_id: local-80a44513d0079339733563bf12a12be5ee1a4d78c2a530bc505a694485c505d5
importance: 4
confidence: 1
---
# Summary

The user created a diagnostic script to quantify the brightness/darkness distribution of PNG evidence files compared to baseline gold renders. This allows for a quantitative comparison of render quality or exposure levels.

## Facts
- Script calculates luminance statistics (darkness thresholds, mean, max) for images in evidence directory.
- Compares evidence images against reference "gold" renders using a custom goldmap module.
- LSP diagnostic indicates 'goldmap' import could not be resolved by Pyright, though it relies on a manual sys.path insertion.

## Concepts
- luminance analysis
- image statistics
- gold render comparison
- Python sys.path manipulation

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_aa4dba71/dark_share.py`

_Importance: 4 · Confidence: 1_
