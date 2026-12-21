---
type: FileRead
title: Read connection-switcher.tsx React component
description: Hermes desktop app chat sidebar connection switcher
resource: agentmemory://observation/obs_muo0k2n3_5cb52edc3f1a
tags: ["React component", "nanostores state management", "dropdown menu UI", "connection switching", "TypeScript", "fileread"]
timestamp: 2026-09-30T11:20:04.956106+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 4
confidence: 1
---
# Summary

Read the ConnectionSwitcher React component from the Hermes desktop app. The component renders a dropdown for switching between registered connections, supports search when connection count exceeds a threshold, handles keyboard navigation, and integrates with nanostores for connection state. This is routine code exploration of a UI feature file.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx
- Component: ConnectionSwitcher with props compact (boolean) and onConnect (callback)
- State management uses nanostores: $connectionsRegistry, $activeConnectionId, $pendingConnectionId, selectConnection
- UI uses Radix UI dropdown-menu primitives and Codicon icons
- Features connection search, sorting via sortConnectionsForDisplay, keyboard Escape handling, haptic feedback, local device switching
- Total lines: 288, file size: 10113 bytes (content truncated in output)

## Concepts
- React component
- nanostores state management
- dropdown menu UI
- connection switching
- TypeScript

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx`

_Importance: 4 · Confidence: 1_
