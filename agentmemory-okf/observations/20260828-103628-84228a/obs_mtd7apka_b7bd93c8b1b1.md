---
type: FileRead
title: Read connection-switcher.tsx component
description: Chat sidebar connection switcher with dropdown, search, and IPC registry sync
resource: agentmemory://observation/obs_mtd7apka_b7bd93c8b1b1
tags: ["React component", "connection switcher", "nanostores", "IPC registry sync", "desktop app", "fileread"]
timestamp: 2026-08-28T17:03:35.143477+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 4
confidence: 1
---
# Summary

Read the ConnectionSwitcher component which renders a dropdown for switching desktop connections. It syncs with the connections registry through IPC events, defers initialization until boot completes for primary windows, and conditionally enables search based on connection count.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx
- Component: ConnectionSwitcher({ compact, iconOnly, onConnect })
- Uses nanostores: $desktopBoot, $activeConnectionId, $connectionsRegistry, $pendingConnectionId
- Refreshes registry on mount and via window.hermesDesktop.connections.onChanged IPC events
- Initializes registry only after boot completes, skipping auxiliary/peer windows
- Supports searchable dropdown when connections >= CONNECTION_SEARCH_THRESHOLD
- Kind labels: cloud, local, remote, ssh (i18n from t.settings.connections)
- Sorts connections via sortConnectionsForDisplay; filters via connectionMatchesQuery

## Concepts
- React component
- connection switcher
- nanostores
- IPC registry sync
- desktop app

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx`

_Importance: 4 · Confidence: 1_
