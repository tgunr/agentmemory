---
type: Search
title: Search for session refresh and polling intervals
description: Searching desktop-controller.tsx for session management patterns
resource: agentmemory://observation/obs_mryletoc_95106c23d4c6
tags: ["session management", "polling interval", "setInterval", "React useEffect", "search"]
timestamp: 2026-07-24T07:02:26.741686+00:00
source: agentmemory
session_id: 20260723_164941_fa586b
importance: 5
confidence: 1
---
# Summary

The search identified how the desktop controller manages session refreshes and periodic polling. This reveals the mechanism for keeping session and messaging states synchronized via multiple intervals.

## Facts
- Found 14 matches in /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/desktop-controller.tsx
- refreshSessions is used extensively in various hooks and effect dependencies
- Three distinct setInterval calls exist for polling: CRON_POLL_INTERVAL_MS, MESSAGING_POLL_INTERVAL_MS, and ACTIVE_MESSAGING_SESSION_POLL_INTERVAL_MS

## Concepts
- session management
- polling interval
- setInterval
- React useEffect

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/desktop-controller.tsx`

_Importance: 5 · Confidence: 1_
