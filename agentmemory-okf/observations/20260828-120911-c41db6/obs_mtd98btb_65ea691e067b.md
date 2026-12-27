---
type: FileRead
title: Read connection-switcher.tsx lines 160-246
description: Connection dropdown menu rendering and keyboard/search behavior
resource: agentmemory://observation/obs_mtd98btb_65ea691e067b
tags: ["React component", "Radix DropdownMenu", "Keyboard navigation", "Search filtering", "Connection switcher", "fileread"]
timestamp: 2026-08-28T17:57:43.245169+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 2
confidence: 1
---
# Summary

This section implements the searchable connection switcher dropdown, including menu layout, Ctrl/Cmd+F search focus handling, arrow-key navigation from the search box, scrollable filtered connection list, empty state, and a gateway management action.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx
- Read offset 160 with limit 90; output ends around line 246 and is truncated.
- DropdownMenuContent uses align="start", collisionPadding={8}, side="top", and min-w-52 max-w-72; searchable mode adds w-72 overflow-hidden p-0.
- When searchable, Ctrl/Cmd+F is captured, prevents default propagation, calls closeFindBar(), and focuses/selects searchInputRef.
- Search input handles ArrowDown/ArrowUp by focusing the first or last non-disabled [role="menuitemradio"] result.
- Radio group uses onValueChange={choose}, ref={connectionListRef}, and value={activeConnectionId ?? ''}.
- Searchable radio group has h-48 max-h-[calc(var(--radix-dropdown-menu-content-available-height)-4.5rem)] overflow-y-auto p-1.
- Empty search results show t.settings.connections.noSearchResults.
- Each displayed connection renders DropdownMenuRadioItem with ConnectionLabel.
- Final menu item calls onConnect and shows ManageGatewaysLabel with t.profiles.connectGateway.

## Concepts
- React component
- Radix DropdownMenu
- Keyboard navigation
- Search filtering
- Connection switcher

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx`

_Importance: 2 · Confidence: 1_
