---
type: file_write
title: Create offline_check.py script
description: Writing image analysis script for goldmap testing
resource: agentmemory://observation/obs_mxoq0mpk_b516a58c6a9a
tags: ["image luminance analysis", "ground detection", "numpy image processing", "goldmap", "file_write"]
timestamp: 2026-12-15T13:11:54.872007+00:00
source: agentmemory
session_id: local-80a44513d0079339733563bf12a12be5ee1a4d78c2a530bc505a694485c505d5
importance: 5
confidence: 1
---
# Summary

A Python script was created to perform offline quality assurance on image thumbnails. The script calculates luminance, identifies ground candidates using the goldmap library, and computes coverage statistics for 'ground' and 'art' segments.

## Facts
- The script uses numpy, PIL, and a custom 'goldmap' module
- It processes specific thumbnail paths in /audit/thumbs
- Analyzes luminance (lum) and ground candidates via goldmap.ground_candidates
- Outputs debug statistics (mean, min, max, corners) and saves processed images to /tmp/

## Concepts
- image luminance analysis
- ground detection
- numpy image processing
- goldmap

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_aa4dba71/offline_check.py`

_Importance: 5 · Confidence: 1_
