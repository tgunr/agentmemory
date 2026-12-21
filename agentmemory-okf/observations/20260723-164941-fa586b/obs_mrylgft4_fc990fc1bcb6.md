---
type: FileRead
title: Read desktop-controller.tsx lines 400-414
description: useSessionListActions hook usage and secondary window guard
resource: agentmemory://observation/obs_mrylgft4_fc990fc1bcb6
tags: ["React hooks", "useSessionListActions", "secondary window handling", "desktop app session synchronization", "fileread"]
timestamp: 2026-07-24T07:03:42.078324+00:00
source: agentmemory
session_id: 20260723_164941_fa586b
importance: 3
confidence: 1
---
# Summary

Read a slice of desktop-controller.tsx showing session list action hooks and a useEffect that prevents shared session list re-pulling in secondary/pop-out windows. This reveals how the desktop app coordinates session state across multiple windows and scopes actions by profile.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/desktop-controller.tsx
- File size: 49998 bytes, total lines: 1373
- Read offset 400-414, truncated; next offset is 415
- Destructured actions from useSessionListActions({ profileScope }): loadMoreMessagingForPlatform, loadMoreSessions, loadMoreSessionsForProfile, refreshCronJobs, refreshMessagingSessions, refreshSessions
- useEffect returns early if isSecondaryWindow() is true, skipping re-pull for pop-out windows

## Concepts
- React hooks
- useSessionListActions
- secondary window handling
- desktop app session synchronization

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/desktop-controller.tsx`

_Importance: 3 · Confidence: 1_
