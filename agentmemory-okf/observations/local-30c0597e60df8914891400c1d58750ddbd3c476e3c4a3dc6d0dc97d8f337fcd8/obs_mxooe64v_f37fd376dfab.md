---
type: CommandRun
title: Run QA script and analyze metrics
description: Executing qa.py and filtering final_metrics.json for specific GIDs
resource: agentmemory://observation/obs_mxooe64v_f37fd376dfab
tags: ["QA metrics", "ink density", "coverage analysis", "data filtering", "commandrun"]
timestamp: 2026-12-15T12:26:27.343669+00:00
source: agentmemory
session_id: local-30c0597e60df8914891400c1d58750ddbd3c476e3c4a3dc6d0dc97d8f337fcd8
importance: 5
confidence: 1
---
# Summary

The user executed a QA script to evaluate geometric and ink metrics for specific assets. The output provides a summary of corner values, coverage, and ink density across different classes (A, C, D, L), highlighting specific edge cases and outliers.

## Facts
- Command ran python3 qa.py and parsed final_metrics.json
- Analyzed specific GIDs: 99, 209, 72, 90, 226, 18, 133, 9, 91, 205, 67
- Identified corner > 60 outliers: GIDs 66, 70, 71, 72, 90, 226
- Identified faint ink50 < 25 outlier: GID 92
- Metric types: corner, cov (coverage), ink50, gain, cls (class)

## Concepts
- QA metrics
- ink density
- coverage analysis
- data filtering

## Files
- `qa.py`
- `final_metrics.json`

_Importance: 5 · Confidence: 1_
