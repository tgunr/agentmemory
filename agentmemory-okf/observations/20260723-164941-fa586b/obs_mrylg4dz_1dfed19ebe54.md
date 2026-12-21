---
type: Search
title: Located polling interval constants in desktop-controller.tsx
description: Search for MESSAGING_POLL_INTERVAL_MS and CRON_POLL_INTERVAL_MS in the desktop controller source
resource: agentmemory://observation/obs_mrylg4dz_1dfed19ebe54
tags: ["polling interval constants", "window.setInterval", "desktop controller", "TypeScript / React component", "search"]
timestamp: 2026-07-24T07:03:27.278178+00:00
source: agentmemory
session_id: 20260723_164941_fa586b
importance: 2
confidence: 1
---
# Summary

A search of the desktop controller component found two distinct polling interval constants: cron polling every 30s and messaging polling every 10s. Both are used to drive window.setInterval tick loops further down the file, which matters when tuning latency or CPU usage of background polling.

## Facts
- CRON_POLL_INTERVAL_MS is defined as 30_000 (30 seconds) at line 145 of desktop-controller.tsx
- MESSAGING_POLL_INTERVAL_MS is defined as 10_000 (10 seconds) at line 150 of desktop-controller.tsx
- The cron tick loop is scheduled with window.setInterval(tick, CRON_POLL_INTERVAL_MS) at line 913
- The messaging tick loop is scheduled with window.setInterval(tick, MESSAGING_POLL_INTERVAL_MS) at line 936

## Concepts
- polling interval constants
- window.setInterval
- desktop controller
- TypeScript / React component

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/desktop-controller.tsx`

_Importance: 2 · Confidence: 1_
