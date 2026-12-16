---
type: Search
title: Search for token savings logic in viewer
description: grep results for metric calculation in index.html
resource: agentmemory://observation/obs_mrxfd3bh_8e62ba1ed6e3
tags: ["token savings calculation", "cost estimation", "metric visualization", "search"]
timestamp: 2026-07-23T11:25:22.058369+00:00
source: agentmemory
session_id: 20260723_062140_1fd64b
importance: 4
confidence: 1
---
# Summary

The user searched for how token savings and metrics are calculated in the viewer component. The grep results reveal the mathematical formulas used to estimate full vs. injected tokens and the resulting cost savings display in the UI.

## Facts
- estFull is calculated as totalObs * 80
- estInjected is calculated as sessions.length * tokenBudget
- savings percentage is calculated as (1 - estInjected / estFull) * 100
- tokensSaved is the difference between estFull and estInjected
- costDollars is derived from tokensSaved (rate of 0.3 per 1000 tokens)

## Concepts
- token savings calculation
- cost estimation
- metric visualization

## Files
- `/Volumes/AI/agentmemory/src/viewer/index.html`

_Importance: 4 · Confidence: 1_
