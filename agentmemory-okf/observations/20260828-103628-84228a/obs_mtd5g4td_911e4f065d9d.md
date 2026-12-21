---
type: FileRead
title: ConnectionSwitcher component source read
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx
resource: agentmemory://observation/obs_mtd5g4td_911e4f065d9d
tags: ["React component", "nanostores", "connection registry", "dropdown menu", "fileread"]
timestamp: 2026-08-28T16:11:48.958257+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 3
confidence: 1
---
# Summary

Read the ConnectionSwitcher React component source. It manages a dropdown for selecting desktop registry connections, using nanostores for reactive state and handling boot lifecycle, window type checks, and connection registry refreshes. The component supports search, sorting, and i18n labels for connection kinds.

## Facts
- Component exports ConnectionSwitcher with props { compact?: boolean, onConnect?: () => void }
- Uses nanostores: $connectionsRegistry, $activeConnectionId, $pendingConnectionId, $desktopBoot via useStore
- Imports connection display helpers: CONNECTION_SEARCH_THRESHOLD, connectionMatchesQuery, connectionTooltip, sortConnectionsForDisplay
- Refreshes connections registry on mount and listens to window.hermesDesktop.connections.onChanged
- Initializes connections registry only when boot.running is false and window is not auxiliary or peer instance
- Renders a DropdownMenu with searchable connection list when connection count meets threshold
- File content was truncated after line 92 in the read output

## Concepts
- React component
- nanostores
- connection registry
- dropdown menu

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx`

_Importance: 3 · Confidence: 1_
