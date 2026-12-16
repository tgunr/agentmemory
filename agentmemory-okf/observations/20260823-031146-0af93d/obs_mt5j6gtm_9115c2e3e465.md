---
type: Search
title: Search for unread/badge/dot patterns in TSX files
description: Scanning workspace for notification and badge implementations
resource: agentmemory://observation/obs_mt5j6gtm_9115c2e3e465
tags: ["unread session count", "UI badge pattern", "state management", "session-dot-state", "search"]
timestamp: 2026-08-23T08:14:03.175817+00:00
source: agentmemory
session_id: 20260823_031146_0af93d
importance: 3
confidence: 1
---
# Summary

The search identified how unread counts and badges are implemented in the titlebar controls. Specifically, it surfaced the $unreadSessionCount state and the Badge component usage within titlebar tools.

## Facts
- Found 107 matches related to "unread", "badge", or "dot"
- Identified import of $unreadSessionCount from @/store/session-dot-state
- TitlebarToolSide type includes an optional 'badge' property
- LayoutGlyph component uses a badge for "back to how it was" visual state

## Concepts
- unread session count
- UI badge pattern
- state management
- session-dot-state

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/titlebar-controls.tsx`

_Importance: 3 · Confidence: 1_
