---
type: CommandRun
title: Run QA script for mapping analysis
description: Executing qa.py to evaluate mapping statistics
resource: agentmemory://observation/obs_mxoo8xc1_cc7c7afe9623
tags: ["QA automation", "statistical mapping analysis", "corner detection", "ink level analysis", "commandrun"]
timestamp: 2026-12-15T12:22:22.657028+00:00
source: agentmemory
session_id: local-30c0597e60df8914891400c1d58750ddbd3c476e3c4a3dc6d0dc97d8f337fcd8
importance: 4
confidence: 1
---
# Summary

The user ran a quality assurance script to analyze mapping results across different categories (A, C, D, L). The output provides statistical distributions for corner values, coverage, and ink levels, helping to identify outliers or mapping errors.

## Facts
- Script executed: python3 qa.py
- Category A has 131 samples with corner max of 86.0
- Category C has 21 samples with corner p90 of 118.5
- Category D has 71 samples with corner p90 of 1.0
- Sheet dimensions: D (1648, 3870), C/L/A (1648, 1720)
- Identified corner values > 60 for categories A and C

## Concepts
- QA automation
- statistical mapping analysis
- corner detection
- ink level analysis

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_5d16d3de/work/qa.py`

_Importance: 4 · Confidence: 1_
