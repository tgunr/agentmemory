---
type: CommandRun
title: Filter metrics for high corner_max or coverage
description: Analyzing v2_metrics.json via python script
resource: agentmemory://observation/obs_mxonwb5m_ce613540457e
tags: ["data filtering", "metrics analysis", "python json parsing", "commandrun"]
timestamp: 2026-12-15T12:12:34.042327+00:00
source: agentmemory
session_id: local-30c0597e60df8914891400c1d58750ddbd3c476e3c4a3dc6d0dc97d8f337fcd8
importance: 3
confidence: 1
---
# Summary

The user executed a python snippet to parse a JSON metrics file, filtering for specific thresholds in corner_max and coverage. This helps identify assets with high geometric or coverage outliers.

## Facts
- Command filters v2_metrics.json for entries where corner_max > 60 or coverage (cov) > 0.6
- Results include various asset types: SVG, JPG, PNG
- Metrics include gid, cls, ext, cat, title, Lbg, ground, cov, gold_mean, and corner_max
- Identified problematic or significant entries like gid 99 (cov 0.99) and several Tree_Art entries

## Concepts
- data filtering
- metrics analysis
- python json parsing

## Files
- `v2_metrics.json`

_Importance: 3 · Confidence: 1_
