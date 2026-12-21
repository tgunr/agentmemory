---
type: Search
title: Grep viewer dashboard for functionMetrics and token savings logic
description: Located token-savings estimation code in the dashboard viewer HTML
resource: agentmemory://observation/obs_mrxhfb3q_26e92fddd7b5
tags: ["token savings estimation", "dashboard viewer", "functionMetrics", "innerHTML rendering", "graph visualization sidebar", "memory observation metrics", "search"]
timestamp: 2026-07-23T12:23:04.690892+00:00
source: agentmemory
session_id: 20260723_062140_1fd64b
importance: 3
confidence: 1
---
# Summary

Grepped the dashboard viewer HTML to find where token-savings metrics are computed. The savings figure is derived from an assumed 80 tokens per observation (estimated full cost) versus session count × tokenBudget (estimated injected cost), yielding a percentage and an absolute tokensSaved value. Also mapped the innerHTML-based rendering structure for all dashboard views.

## Facts
- Command: grep -n "functionMetrics\|tokenSavings\|HTML\|var fMetrics\|estFull\|estInjected" on /Volumes/AI/agentmemory/src/viewer/index.html (exit code 0)
- Line 1413: `var fMetrics = h.functionMetrics || [];` — reads functionMetrics from health payload
- Line 1447: `var estFull = totalObs * 80;` — assumes 80 tokens per observation as full-context baseline
- Line 1448: `var estInjected = d.sessions.length * tokenBudget;` — injected tokens estimated from session count × tokenBudget
- Line 1449: savings computed as `Math.round((1 - estInjected / Math.max(estFull, 1)) * 100)`
- Line 1451: `var tokensSaved = Math.max(0, estFull - estInjected);`
- No occurrence of the literal identifier `tokenSavings` found; the value is named `savings` and `tokensSaved`
- Dashboard renders many views via `el.innerHTML` (sessions, memories, timeline, graph, lessons, actions, crystals); graph view built at lines 1692-2138 with canvas `graph-canvas` and `graph-sidebar`
- Loading placeholders include "Loading dashboard...", "Loading memories...", "Loading sessions...", "Loading activity...", "Loading lessons...", "Loading actions...", "Loading crystals..."
- Delete-memory confirmation modal built at line 2530 with data-action="confirm-delete-memory"

## Concepts
- token savings estimation
- dashboard viewer
- functionMetrics
- innerHTML rendering
- graph visualization sidebar
- memory observation metrics

## Files
- `/Volumes/AI/agentmemory/src/viewer/index.html`

_Importance: 3 · Confidence: 1_
