---
type: FileRead
title: Read ConnectionSwitcher component source
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx
resource: agentmemory://observation/obs_mtd80gqd_b1ff7961522f
tags: ["React component", "Nanostores state management", "Dropdown menu UI", "Connection registry", "i18n", "conmutador de conexiones", "fileread"]
timestamp: 2026-08-28T17:23:36.754928+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

Read the ConnectionSwitcher.tsx component which implements a desktop sidebar connection switcher. It manages connection selection via Nanostores, provides searchable dropdown UI with i18n support, and synchronizes the connections registry through IPC event listeners. The component handles boot-state-aware initialization and refreshes the registry on connection changes.

## Facts
- Component name: ConnectionSwitcher, accepts compact, iconOnly, and onConnect props
- Uses Nanostores (useStore) with $connectionsRegistry, $activeConnectionId, $pendingConnectionId, $desktopBoot stores
- Imports connection utilities from @/lib/connection-display: CONNECTION_SEARCH_THRESHOLD, connectionMatchesQuery, connectionTooltip, sortConnectionsForDisplay
- Imports store actions from @/store/connections: initializeConnectionsRegistry, refreshConnectionsRegistry, selectConnection
- Refreshes connections registry on mount and listens to window.hermesDesktop.connections.onChanged for registry updates
- Initializes connections registry only when boot is not running and window is neither auxiliary nor peer instance
- Renders a dropdown menu with search, radio group for connection selection, kind labels (cloud/local/remote/ssh), and haptic feedback trigger

## Concepts
- React component
- Nanostores state management
- Dropdown menu UI
- Connection registry
- i18n
- conmutador de conexiones

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx`

_Importance: 5 · Confidence: 1_
