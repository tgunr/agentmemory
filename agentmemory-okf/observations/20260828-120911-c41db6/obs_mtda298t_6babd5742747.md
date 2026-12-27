---
type: FileRead
title: Read ConnectionSwitcher React component (first 60 of 340 lines)
description: Desktop app chat sidebar connection switcher, partial read truncated
resource: agentmemory://observation/obs_mtda298t_6babd5742747
tags: ["React TSX component", "nanostores", "connection registry", "desktop app IPC events", "dropdown menu search", "i18n", "fileread"]
timestamp: 2026-08-28T18:20:59.594855+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 2
confidence: 1
---
# Summary

The agent read the first 60 lines of the connection switcher component to understand how the chat sidebar switches between desktop registry connections. The file is a React/TSX component driven by nanostores and an IPC-backed connections registry, with a searchable dropdown. Only the initial imports and the top-of-file effect were visible, so the rendering and search-filter logic remains unread.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx
- File is 340 lines total, 12517 bytes; read limit 60 from offset 1, so content is truncated and continues at offset=61
- Exports ConnectionSwitcher component with props compact?: boolean, iconOnly?: boolean, onConnect: () => void
- Uses @nanostores/react useStore plus React useEffect, useMemo, useRef, useState; local state for searchQuery and menuOpen, refs for connectionListRef and searchInputRef
- Imports UI components Button, Codicon and dropdown-menu primitives (DropdownMenu, DropdownMenuContent, DropdownMenuItem, DropdownMenuRadioGroup, DropdownMenuRadioItem, dropdownMenuRow, DropdownMenuSearch, DropdownMenuSeparator, DropdownMenuTrigger) from @/components/ui/dropdown-menu
- Imports DesktopRegistryConnection type from @/global, useI18n from @/i18n, and CONNECTION_SEARCH_THRESHOLD, connectionMatchesQuery, connectionTooltip, sortConnectionsForDisplay from @/lib/connection-display
- Imports triggerHaptic from @/lib/haptics, Loader2 from @/lib/icons, cn from @/lib/utils, ConnectionGlyph from ./connection-glyph
- Subscribes to stores $desktopBoot, $connectionsRegistry, $activeConnectionId, $pendingConnectionId and calls initializeConnectionsRegistry / refreshConnectionsRegistry / selectConnection from @/store/connections; also closeFindBar from @/store/find-in-page and notifyError from @/store/notifications
- useEffect calls refreshConnectionsRegistry() and registers window.hermesDesktop?.connections?.onChanged callback to refresh on local IPC events (comments state events are IPC notifications, not remote polling, so second Settings window or removal/edit is reflected)
- Also imports isAuxiliaryWindow and isPeerInstanceWindow from @/store/windows

## Concepts
- React TSX component
- nanostores
- connection registry
- desktop app IPC events
- dropdown menu search
- i18n

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx`

_Importance: 2 · Confidence: 1_
