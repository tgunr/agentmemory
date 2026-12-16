---
type: discovery
title: Inspect session list DOM structure
description: Browser console inspection of the session list element
resource: agentmemory://observation/obs_mrtm7iv8_773dd5f59c54
tags: ["DOM inspection", "data attributes", "session management UI", "discovery"]
timestamp: 2026-07-20T19:25:54.880669+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 3
confidence: 1
---
# Summary

Executed a JavaScript snippet in the browser console to inspect the internal HTML of the session list container. This reveals the DOM structure used to represent individual sessions and their associated data attributes.

## Facts
- The element with ID 'view-sessions' contains a list of sessions with class 'session-list'.
- Each session item has a 'data-session-id' attribute (e.g., '20260720_142132_967523').
- Sessions include project names, status badges (e.g., 'active'), and metadata like timestamp and observation count.

## Concepts
- DOM inspection
- data attributes
- session management UI

_Importance: 3 · Confidence: 1_
