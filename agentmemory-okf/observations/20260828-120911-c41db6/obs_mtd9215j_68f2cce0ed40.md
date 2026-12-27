---
type: FileRead
title: ConnectionSwitcher component read (lines 40-130)
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx
resource: agentmemory://observation/obs_mtd9215j_68f2cce0ed40
tags: ["React component", "connection registry", "desktop IPC", "i18n", "state management", "fileread"]
timestamp: 2026-08-28T17:52:49.492990+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

Read the ConnectionSwitcher React component that manages connection selection in the chat sidebar. It subscribes to registry changes via desktop IPC, initializes connections on boot, filters connections by search above a threshold, and includes a temporary diagnostic log flagged for removal once the gateway switcher bug is fixed.

## Facts
- Component ConnectionSwitcher accepts compact, iconOnly, and onConnect props
- Reads Zustand-like stores: $connectionsRegistry, $activeConnectionId, $desktopBoot, $pendingConnectionId
- Listens to window.hermesDesktop.connections.onChanged IPC to refresh registry on edit/remove events
- TEMP DIAGNOSTIC console.log tagged [GW-DIAG] present, marked for removal after gateway switcher bug resolved
- Returns null when connections.length <= 1
- Connection kinds mapped to i18n labels: cloud, local, remote, ssh
- Escape key listener closes the connection menu and clears search query

## Concepts
- React component
- connection registry
- desktop IPC
- i18n
- state management

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx`

_Importance: 4 · Confidence: 1_
