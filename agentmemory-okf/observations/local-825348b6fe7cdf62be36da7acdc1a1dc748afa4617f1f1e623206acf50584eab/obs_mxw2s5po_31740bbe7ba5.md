---
type: Search
title: Grep searches for env error messages and notes handling in Freefall codebase
description: Post-tool output from terminal command searching src/freefall and app/Sources
resource: agentmemory://observation/obs_mxw2s5po_31740bbe7ba5
tags: ["grep code search", "environment variable error messages", "notes state management", "search"]
timestamp: 2026-12-20T16:43:37.836530+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 3
confidence: 1
---
# Summary

A terminal grep command searched for environment-not-saved error messages in cli.py and notes-handling code in AppState.swift. The searches confirmed that cli.py contains the two error strings about environment variables not being saved/set in Freefall.app, and AppState.swift manages a notes array used for task state and failure fallbacks.

## Facts
- src/freefall/cli.py:1739 contains error message: model {cfg.provider} needs {env}, which is not saved in Freefall.app: tasks will fail
- src/freefall/cli.py:1750 contains error message: model {cfg.provider} needs {env}, which is not set: tasks will fail until you export
- app/Sources/FreefallApp/AppState.swift:34 declares var notes: [String] = []
- app/Sources/FreefallApp/AppState.swift:62 assigns tasks[i].notes = n
- app/Sources/FreefallApp/AppState.swift:67 uses notes: t.notes ?? []
- app/Sources/FreefallApp/AppState.swift:616 documents who receives per-app notes (the planner only)
- app/Sources/FreefallApp/AppState.swift:1161 and 1171 use t.notes?.last as fallback failure messages

## Concepts
- grep code search
- environment variable error messages
- notes state management

## Files
- `src/freefall/cli.py`
- `app/Sources/FreefallApp/AppState.swift`

_Importance: 3 · Confidence: 1_
