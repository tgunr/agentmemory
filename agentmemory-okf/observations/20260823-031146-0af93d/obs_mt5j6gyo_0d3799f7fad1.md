---
type: Search
title: Search for unreadCount usage
description: Searching for unread notification logic in sidebar component
resource: agentmemory://observation/obs_mt5j6gyo_0d3799f7fad1
tags: ["state management", "unread notification logic", "Zustand atom selectors", "conditional rendering", "search"]
timestamp: 2026-08-23T08:14:03.358573+00:00
source: agentmemory
session_id: 20260823_031146_0af93d
importance: 4
confidence: 1
---
# Summary

The search identified how unread counts are tracked and displayed in the chat sidebar. The count is calculated based on a list of finished session IDs from the store and triggers the visibility of a "mark all read" action.

## Facts
- unreadCount is derived from useStore($unreadFinishedSessionIds).length
- The unreadCount variable is used to conditionally render a "mark all read" button in the UI
- The component uses Zustand-style atom selectors (e.g., $unreadFinishedSessionIds)

## Concepts
- state management
- unread notification logic
- Zustand atom selectors
- conditional rendering

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx`

_Importance: 4 · Confidence: 1_
