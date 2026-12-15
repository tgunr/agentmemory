---
type: CommandRun
title: Search token savings logic in viewer
description: grep command execution on index.html
resource: agentmemory://observation/obs_mrxfbq3z_43797ea741b6
tags: ["token savings calculation", "cost estimation", "metrics visualization", "commandrun"]
timestamp: 2026-07-23T11:24:18.284150+00:00
source: agentmemory
session_id: 20260723_062140_1fd64b
importance: 4
confidence: 1
---
# Summary

The user searched for token-related metrics within the viewer's HTML file. The results reveal the JavaScript logic used to calculate and display percentage savings, token counts, and estimated dollar costs in the UI.

## Facts
- Found lines 1413, 1449, 1450, 1451, 1453, and 1456 in /Volumes/AI/agentmemory/src/viewer/index.html
- Savings percentage is calculated as: (1 - estInjected / estFull) * 100
- tokensSaved is calculated as: estFull - estInjected
- Cost calculation uses a multiplier of 0.3 per 1000 tokens

## Concepts
- token savings calculation
- cost estimation
- metrics visualization

## Files
- `/Volumes/AI/agentmemory/src/viewer/index.html`

_Importance: 4 · Confidence: 1_
