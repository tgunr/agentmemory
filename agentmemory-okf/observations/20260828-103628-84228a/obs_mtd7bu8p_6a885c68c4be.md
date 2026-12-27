---
type: FileRead
title: Read profile-switcher.tsx lines 150-209
description: Partial inspection of the desktop profile switcher component
resource: agentmemory://observation/obs_mtd7bu8p_6a885c68c4be
tags: ["React hooks", "Zustand stores", "profile switcher", "fleet mode", "fileread"]
timestamp: 2026-08-28T17:04:27.861052+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 2
confidence: 1
---
# Summary

This routine partial read exposed the profile switcher's store bindings, dialog state, and fleet grouping logic. It shows that fleet mode depends on multiple connections and that the active gateway retains its display position during switching.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-switcher.tsx
- Lines 150-209 include store hooks for profiles, profile scope, active gateway profile, profile order, colors, remote overrides, multiple connections, connections registry, active connection id, and fleet roster.
- Component state includes create, rename, delete, and soul dialogs, plus fleet-side rest counterparts and pendingRoute.
- useFleetRoster(multipleConnections) is called in the component.
- restGroups is built only when multipleConnections is true, using buildRestGroups with activeConnectionId, connections, and roster.
- fleet is true when restGroups.length is greater than 0.
- activeConnection is resolved from registry connections by activeConnectionId.
- fleetSequence orders connections for display while keeping the active gateway in its registry slot.

## Concepts
- React hooks
- Zustand stores
- profile switcher
- fleet mode

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-switcher.tsx`

_Importance: 2 · Confidence: 1_
