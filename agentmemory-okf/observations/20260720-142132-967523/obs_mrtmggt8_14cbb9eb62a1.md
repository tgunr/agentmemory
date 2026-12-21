---
type: FileRead
title: Read viewer index.html lines 3490-3559
description: Project dashboard rendering, WebSocket polling, and reconnection logic
resource: agentmemory://observation/obs_mrtmggt8_14cbb9eb62a1
tags: ["WebSocket reconnection polling", "HTML escaping with esc()", "setInterval polling loop", "vanilla JavaScript DOM manipulation", "fileread"]
timestamp: 2026-07-20T19:32:52.119212+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 2
confidence: 1
---
# Summary

Read a chunk of the viewer index.html containing the project summary/stats HTML rendering and the WebSocket/polling reconnection machinery. The code shows a 10-second polling loop that refreshes the active tab (dashboard, memories, sessions, activity) and periodically attempts WebSocket reconnection when the socket is not open. This is routine frontend infrastructure for real-time updates in the agent memory viewer.

## Facts
- File path: /Volumes/AI/agentmemory/src/viewer/index.html
- Total file size: 201485 bytes, 4210 lines
- Read range: lines 3490-3559 (70 lines), truncated with hint to use offset=3560
- Project Summary card rendered when p.summary exists, using esc() for HTML safety
- Project Stats card displays Sessions, Total Obs, and Updated timestamp via formatTime()
- WebSocket constants: WS_MAX_RETRIES=4, DIRECT_FAILURE_THRESHOLD=2, WS_REPROBE_EVERY_TICKS=6
- Polling interval POLL_INTERVAL_MS=10000ms; reloads active tab content each tick
- Poll loop reprobes WebSocket connection every 6 ticks if not in OPEN state
- setWsStatus() updates #ws-status element text and class

## Concepts
- WebSocket reconnection polling
- HTML escaping with esc()
- setInterval polling loop
- vanilla JavaScript DOM manipulation

## Files
- `/Volumes/AI/agentmemory/src/viewer/index.html`

_Importance: 2 · Confidence: 1_
