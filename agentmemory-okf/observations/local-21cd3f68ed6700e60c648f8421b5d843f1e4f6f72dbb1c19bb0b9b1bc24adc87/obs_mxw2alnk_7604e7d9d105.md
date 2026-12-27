---
type: file_edit
title: Patch html_extract.py to initialize score from link.score instead of 0.0
description: opportunity_scanner/html_extract.py around line 342
resource: agentmemory://observation/obs_mxw2alnk_7604e7d9d105
tags: ["scoring", "link extraction", "html extraction", "file_edit"]
timestamp: 2026-12-20T16:29:58.688969+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 5
confidence: 1
---
# Summary

A patch replaced the hardcoded zero initialization of the scoring variable with a float conversion of the link's existing score, so accumulated link scores carry into the subsequent scoring logic instead of being discarded.

## Facts
- Changed `score = 0.0` to `score = float(link.score)` in /home/davec/.hermes/kanban/workspaces/t_a432cdc0/opportunity_scanner/html_extract.py
- Edit located near line 342, before the `if len(text) >= 25: score += 2.0` block
- Lint passed with no output

## Concepts
- scoring
- link extraction
- html extraction

## Files
- `/home/davec/.hermes/kanban/workspaces/t_a432cdc0/opportunity_scanner/html_extract.py`

_Importance: 5 · Confidence: 1_
