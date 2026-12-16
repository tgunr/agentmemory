---
type: file_write
title: Create measurement script for candidate v2 rules
description: Writing measure.py to evaluate audited thumbs against audit classes
resource: agentmemory://observation/obs_mxonvpov_4bc1bdb2a6a5
tags: ["image metrics", "luminosity analysis", "statistical summary", "data auditing", "file_write"]
timestamp: 2026-12-15T12:12:06.223483+00:00
source: agentmemory
session_id: local-30c0597e60df8914891400c1d58750ddbd3c476e3c4a3dc6d0dc97d8f337fcd8
importance: 5
confidence: 1
---
# Summary

A Python script was created to automate the measurement of candidate v2 rules across 227 audited thumbnails. The script calculates statistical metrics for various audit classes to evaluate the performance of background-aware rendering.

## Facts
- The script uses numpy and PIL to calculate metrics (corner_max, border_mean, gold_mean, cov) from image luminosity.
- It classifies designs into four categories (C, D, L, A) based on hardcoded ID lists.
- It utilizes a custom module `goldmap` to render v2 rules (background-aware + faint lift).
- Results are summarized to stdout and saved to /work/v2_metrics.json.

## Concepts
- image metrics
- luminosity analysis
- statistical summary
- data auditing

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_5d16d3de/work/measure.py`

_Importance: 5 · Confidence: 1_
