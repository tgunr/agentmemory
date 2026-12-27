---
type: FileRead
title: Read ConnectionSwitcher React component
description: Desktop chat sidebar connection switcher implementation
resource: agentmemory://observation/obs_mtd480jf_bd8d5454edfe
tags: ["React component", "nanostores", "connection registry", "desktop app", "i18n", "dropdown menu", "fileread"]
timestamp: 2026-08-28T15:37:30.552131+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 2
confidence: 1
---
# Summary

The read exposed the React sidebar component used to switch desktop connections. It manages a sorted connection registry, optional search filtering, and registry refresh driven by IPC events. This context is useful for understanding how the chat sidebar lists and activates connections.

## Facts
- File is a React component at /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx.
- Component signature accepts compact optional boolean and onConnect callback.
- Uses useStore from @nanostores/react for $connectionsRegistry, $activeConnectionId, $desktopBoot, and $pendingConnectionId.
- Imports connection helpers from @/lib/connection-display including CONNECTION_SEARCH_THRESHOLD, connectionMatchesQuery, connectionTooltip, and sortConnectionsForDisplay.
- Imports store actions initializeConnectionsRegistry, refreshConnectionsRegistry, and selectConnection from @/store/connections.
- Mount effect refreshes the registry and subscribes to window.hermesDesktop connections onChanged IPC events to keep the list current.
- Initializes the registry when boot is not running and the window is neither auxiliary nor a peer instance.
- Connections are sorted for display, the active connection is looked up by id, and filtering is enabled when the connection count reaches CONNECTION_SEARCH_THRESHOLD.
- Uses dropdown menu components, ConnectionGlyph, Loader2, haptic trigger, i18n, notifications, and find-in-page close helpers.

## Concepts
- React component
- nanostores
- connection registry
- desktop app
- i18n
- dropdown menu

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx`

_Importance: 2 · Confidence: 1_
