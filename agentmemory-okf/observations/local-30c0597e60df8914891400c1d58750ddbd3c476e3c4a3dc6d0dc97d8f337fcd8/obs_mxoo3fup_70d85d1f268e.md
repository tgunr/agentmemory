---
type: CommandRun
title: Run experiment.py audit
description: Executing statistical analysis script in terminal
resource: agentmemory://observation/obs_mxoo3fup_70d85d1f268e
tags: ["statistical audit", "data distribution analysis", "performance profiling", "percentile calculation", "commandrun"]
timestamp: 2026-12-15T12:18:06.721321+00:00
source: agentmemory
session_id: local-30c0597e60df8914891400c1d58750ddbd3c476e3c4a3dc6d0dc97d8f337fcd8
importance: 4
confidence: 1
---
# Summary

The user ran a Python experiment script to audit statistical distributions of various metrics (corner, cov, ink50) across different datasets (A, C, D, L). The results provide a comparative view of different calculation strategies (audit, nearest, max, percentile).

## Facts
- Script `experiment.py` was executed with `time` to measure performance.
- Output includes four analysis modes: audit, nearest, max, and percentile.
- Data distributions across categories A, C, D, and L are reported for 'corner', 'cov', and 'ink50' metrics.
- Execution time: real 0m13.096s, user 0m12.874s, sys 0m0.132s.
- Identified edge cases: corner>60 and faint (ink50<25).

## Concepts
- statistical audit
- data distribution analysis
- performance profiling
- percentile calculation

## Files
- `experiment.py`

_Importance: 4 · Confidence: 1_
