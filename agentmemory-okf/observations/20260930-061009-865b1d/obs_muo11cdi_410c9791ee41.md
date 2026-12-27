---
type: FileRead
title: Read connection-switcher.tsx React component
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx
resource: agentmemory://observation/obs_muo11cdi_410c9791ee41
tags: ["React component", "nanostores state management", "Dropdown menu UI", "Connection switching", "Internationalization (i18n)", "fileread"]
timestamp: 2026-09-30T11:33:30.722923+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 4
confidence: 1
---
# Summary

Read the ConnectionSwitcher component source, which renders a dropdown for switching between desktop registry connections. It handles search/filtering, keyboard escape handling, haptic feedback, and local device dialog integration. The output was truncated mid-function at the choose() handler.

## Facts
- Component ConnectionSwitcher accepts { compact?, onConnect? } props and returns null when connections.length <= 1
- Uses nanostores: $connectionsRegistry, $activeConnectionId, $pendingConnectionId, selectConnection
- Imports connection display utilities: CONNECTION_SEARCH_THRESHOLD, connectionMatchesQuery, connectionTooltip, sortConnectionsForDisplay
- Implements search filtering, Escape-to-close menu, scroll-to-active on open, and triggerHaptic('selection') on choose
- Local connection selection triggers requestLocalDevice dialog via useLocalDeviceSwitch()
- Uses DropdownMenu primitive components and Codicon icons; i18n via useI18n()

## Concepts
- React component
- nanostores state management
- Dropdown menu UI
- Connection switching
- Internationalization (i18n)

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx`

_Importance: 4 · Confidence: 1_
