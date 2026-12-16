---
type: CommandRun
title: Run QA and Goldmap probe script
description: Executing quality assurance and visual goldmap verification
resource: agentmemory://observation/obs_mxooiz17_d6a7f56c0076
tags: ["QA automation", "goldmap rendering", "ink coverage analysis", "corner metrics", "commandrun"]
timestamp: 2026-12-15T12:30:11.419056+00:00
source: agentmemory
session_id: local-30c0597e60df8914891400c1d58750ddbd3c476e3c4a3dc6d0dc97d8f337fcd8
importance: 5
confidence: 1
---
# Summary

The user executed a diagnostic command combining a QA script and a custom Python probe. This was done to inspect corner values, ink density, and ground coverage for specific design IDs (99 and 92) to identify potential manufacturing or design flaws.

## Facts
- Ran qa.py to analyze corner metrics and ink coverage across design sheets A, C, D, and L.
- Corner metrics identified several outliers with values > 60 (e.g., IDs 66, 70, 71, 72, 90, 190, 191, 226).
- Design 92 shows 0.0 coverage (cov) and Design 99 shows 0.022 coverage.
- Sheet dimensions: D (1648x3870), C/L (1648x1720), A (1648x1720).
- A custom Python snippet used goldmap (gm) and measure modules to render and save probe images.

## Concepts
- QA automation
- goldmap rendering
- ink coverage analysis
- corner metrics

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_5d16d3de/work/qa.py`

_Importance: 5 · Confidence: 1_
