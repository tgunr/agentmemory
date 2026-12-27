---
type: FileRead
title: Read ConnectionSwitcher component source
description: Lines 40-134 of connection-switcher.tsx
resource: agentmemory://observation/obs_mtd8ak5m_dfb96b12fce5
tags: ["React component", "connection management", "desktop app sidebar", "i18n", "store hooks", "fileread"]
timestamp: 2026-08-28T17:31:27.749507+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 3
confidence: 1
---
# Summary

Read the ConnectionSwitcher React component which manages connection switching in the desktop chat sidebar. The component handles registry refreshes, boot-state-dependent initialization, search filtering, active-connection scrolling, and escape-to-close behavior. It renders null when there is one or zero connections.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx
- Component: ConnectionSwitcher with props compact, iconOnly, onConnect
- Uses useI18n, useStore ($connectionsRegistry, $activeConnectionId, $desktopBoot, $pendingConnectionId)
- useEffect refreshes connections registry on mount and listens to window.hermesDesktop.connections.onChanged
- useEffect initializes connections registry when boot.running changes, skipping auxiliary/peer windows
- Returns null when connections.length <= 1
- choose() calls triggerHaptic('selection') and selectConnection() with error notification fallback
- Includes escape key handler to close menu and clear search query

## Concepts
- React component
- connection management
- desktop app sidebar
- i18n
- store hooks

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx`

_Importance: 3 · Confidence: 1_
