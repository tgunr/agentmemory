---
type: FileRead
title: Read viewer/index.html tab switching and WebSocket logic
description: Read lines 3529-3558 of 4210-line agent memory viewer HTML file
resource: agentmemory://observation/obs_mrtmc9tw_6494ffcc3e6c
tags: ["JavaScript tab state management", "WebSocket reconnection", "interval polling", "fileread"]
timestamp: 2026-07-20T19:29:36.448161+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 3
confidence: 1
---
# Summary

Read a segment of the agent memory viewer's index.html showing tab activation logic that resets loaded flags and reloads data for dashboard, memories, sessions, or activity tabs, plus periodic WebSocket reconnection probing and a stopPolling utility. This reveals the viewer's real-time state refresh and connection resilience patterns.

## Facts
- File path: /Volumes/AI/agentmemory/src/viewer/index.html
- File size: 201485 bytes, total lines: 4210
- Lines 3529-3541 reload state (dashboard, memories, sessions, activity) when activeTab changes
- Lines 3542-3550 run WebSocket reprobe every WS_REPROBE_EVERY_TICKS ticks, calling connectWs() if socket is not OPEN
- Lines 3554-3558 define stopPolling() which clears pollTimer
- Read was truncated; hint suggests continuing at offset=3559

## Concepts
- JavaScript tab state management
- WebSocket reconnection
- interval polling

## Files
- `/Volumes/AI/agentmemory/src/viewer/index.html`

_Importance: 3 · Confidence: 1_
