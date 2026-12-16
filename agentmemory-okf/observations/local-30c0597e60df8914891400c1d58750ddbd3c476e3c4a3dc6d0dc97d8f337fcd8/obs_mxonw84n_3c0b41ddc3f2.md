---
type: CommandRun
title: Run performance measurement script
description: Executing measure.py to evaluate v2 base performance
resource: agentmemory://observation/obs_mxonw84n_3c0b41ddc3f2
tags: ["performance benchmarking", "statistical metrics", "python profiling", "commandrun"]
timestamp: 2026-12-15T12:12:30.119981+00:00
source: agentmemory
session_id: local-30c0597e60df8914891400c1d58750ddbd3c476e3c4a3dc6d0dc97d8f337fcd8
importance: 4
confidence: 1
---
# Summary

The user executed a Python performance measurement script to benchmark different data categories (A, C, D, L) under a "background-aware + faint lift" configuration. The results provide median values for various metrics like gold_mean and covariance.

## Facts
- Script version: v2 base: background-aware + faint lift
- Metrics include corner_max, border_mean, gold_mean, and cov for categories A, C, D, and L
- Execution time: real 6.040s, user 5.899s, sys 0.071s
- Category A (n=131): gold_mean med=144.8, cov med=0.123
- Category D (n=71): gold_mean med=169.6, cov med=0.466

## Concepts
- performance benchmarking
- statistical metrics
- python profiling

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_5d16d3de/work/measure.py`

_Importance: 4 · Confidence: 1_
