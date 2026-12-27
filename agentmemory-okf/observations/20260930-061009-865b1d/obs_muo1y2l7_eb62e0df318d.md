---
type: FileRead
title: Read ConnectionSwitcher desktop sidebar component
description: React Nanostores connection switcher in the desktop chat sidebar
resource: agentmemory://observation/obs_muo1y2l7_eb62e0df318d
tags: ["React TypeScript component", "Nanostores", "connection switcher", "dropdown menu", "keyboard accessibility", "local device switching", "i18n labels", "fileread"]
timestamp: 2026-09-30T11:58:57.685202+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 2
confidence: 1
---
# Summary

The observation captures a read of a desktop chat sidebar React component for switching between registry connections. It documents store wiring, display sorting and filtering, menu keyboard behavior, and local device switching, but the file content was cut off before the selection logic completed.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx
- Exports ConnectionSwitcher with props compact boolean and onConnect callback.
- Uses React hooks useState, useRef, useEffect, and useMemo plus useStore from @nanostores/react.
- Imports dropdown menu UI components, i18n, connection-display helpers, haptics, icons, and cn utility.
- Uses stores $connectionsRegistry, $activeConnectionId, and $pendingConnectionId plus selectConnection from store/connections.
- Computes sorted connections with sortConnectionsForDisplay and shows the switcher only when there is more than one connection.
- Adds search filtering when connection count reaches CONNECTION_SEARCH_THRESHOLD using connectionMatchesQuery and kind labels.
- Implements Escape closing with a capture keydown listener, resets search, and scrolls the active checked item into view.
- Includes local device switch dialog state via useLocalDeviceSwitch and a haptic selection trigger in choose.
- Tool output was truncated inside the choose function before full connection selection logic was visible.

## Concepts
- React TypeScript component
- Nanostores
- connection switcher
- dropdown menu
- keyboard accessibility
- local device switching
- i18n labels

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx`

_Importance: 2 · Confidence: 1_
