---
type: Search
title: Found useSessionListActions and refreshMessagingSessions usage in desktop-controller.tsx
description: Searched for session management hook and function references
resource: agentmemory://observation/obs_mrylgd7q_b95a18d09cb1
tags: ["React hooks", "useSessionListActions", "refreshMessagingSessions", "session management", "search"]
timestamp: 2026-07-24T07:03:38.715164+00:00
source: agentmemory
session_id: 20260723_164941_fa586b
importance: 5
confidence: 1
---
# Summary

A search for refreshMessagingSessions and useSessionListActions in desktop-controller.tsx found 5 matches. The hook is imported at line 118, used to obtain refreshMessagingSessions at lines 404-406, and called within a useEffect at line 937 with gatewayState and refreshMessagingSessions as dependencies at line 948. This shows the component relies on the session list actions hook to refresh messaging sessions when gateway state changes.

## Facts
- File searched: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/desktop-controller.tsx
- Line 118: import { useSessionListActions } from './session/hooks/use-session-list-actions'
- Line 404-406: refreshMessagingSessions is destructured from useSessionListActions({ profileScope })
- Line 937: refreshMessagingSessions() is called inside a useEffect callback
- Line 948: useEffect dependency array includes gatewayState and refreshMessagingSessions
- Total matches found: 5

## Concepts
- React hooks
- useSessionListActions
- refreshMessagingSessions
- session management

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/desktop-controller.tsx`

_Importance: 5 · Confidence: 1_
