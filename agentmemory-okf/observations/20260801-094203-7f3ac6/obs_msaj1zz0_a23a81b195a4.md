---
type: FileRead
title: Read use-statusbar-items.tsx
description: Examining status bar item implementations
resource: agentmemory://observation/obs_msaj1zz0_a23a81b195a4
tags: ["React useMemo", "Status bar UI", "Conditional rendering", "Connection status handling", "fileread"]
timestamp: 2026-08-01T15:29:43.243017+00:00
source: agentmemory
session_id: 20260801_094203_7f3ac6
importance: 3
confidence: 1
---
# Summary

The user read a portion of the use-statusbar-items hook to understand how different system statuses (version, connection, gateway, command center) are rendered in the UI. This provides context on how the application displays real-time backend and connection information to the user.

## Facts
- The hook defines several status bar items: backend version status, connection status, command center, and gateway health.
- The connection item shows different styles and labels depending on whether the remote connection is SSH or Cloud.
- The gateway-health item uses different icons (GlyphSpinner, Activity, AlertCircle) based on the current gateway state.
- The command-center item is marked as 'lockedVisible: true', meaning it cannot be hidden.

## Concepts
- React useMemo
- Status bar UI
- Conditional rendering
- Connection status handling

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 3 · Confidence: 1_
