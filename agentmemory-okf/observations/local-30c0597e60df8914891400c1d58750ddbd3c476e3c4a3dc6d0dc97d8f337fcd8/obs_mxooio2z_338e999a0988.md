---
type: file_edit
title: Update ground_candidates logic in goldmap.py
description: Improving candidate selection via area and ring density constraints
resource: agentmemory://observation/obs_mxooio2z_338e999a0988
tags: ["image processing", "background detection", "numpy thresholding", "cluster analysis", "file_edit"]
timestamp: 2026-12-15T12:29:57.227299+00:00
source: agentmemory
session_id: local-30c0597e60df8914891400c1d58750ddbd3c476e3c4a3dc6d0dc97d8f337fcd8
importance: 6
confidence: 1
---
# Summary

The `ground_candidates` function was modified to prevent thin black linework touching the image edges from being incorrectly identified as a dark surround. This is achieved by enforcing a minimum area threshold for candidate clusters and making the ring density requirement configurable.

## Facts
- Added `min_ring` and `min_area` parameters to `ground_candidates` function.
- Implemented an area test `(np.abs(lum - v) <= 24).mean() >= min_area` to prevent thin linework from being identified as background.
- Updated the border ring selection logic to require a minimum number of pixels based on `min_ring`.

## Concepts
- image processing
- background detection
- numpy thresholding
- cluster analysis

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_5d16d3de/work/goldmap.py`

_Importance: 6 · Confidence: 1_
