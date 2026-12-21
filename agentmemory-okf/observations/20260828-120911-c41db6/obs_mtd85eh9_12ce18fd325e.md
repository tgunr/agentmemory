---
type: FileRead
title: Read connection switcher dropdown component (offset 176)
description: Inspected searchable dropdown menu logic and trigger in connection-switcher.tsx
resource: agentmemory://observation/obs_mtd85eh9_12ce18fd325e
tags: ["Radix UI DropdownMenu", "keyboard navigation in dropdowns", "connection switcher sidebar UI", "accessibility aria-label", "React useRef DOM queries", "fileread"]
timestamp: 2026-08-28T17:27:27.114519+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 3
confidence: 1
---
# Summary

Read a mid-section of the desktop app's connection switcher component, revealing how the searchable Radix dropdown menu handles keyboard navigation (arrow keys jump to first/last radio item), filtering state, scroll constraints, and empty-search results. Also captured the beginning of ConnectionSwitcherTrigger, which has an icon-only variant for the sidebar gateway switch. Useful for understanding sidebar connection/gateway switching UI and its accessibility patterns.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx
- Read with offset 176 and limit 160; output truncated.
- searchInputRef.current?.select() is called on dropdown open (line 176-178)
- DropdownMenuSearch handles keydown: ArrowDown focuses first non-disabled [role="menuitemradio"] item via connectionListRef querySelectorAll; ArrowUp focuses last item
- Search input is controlled by searchQuery state via onValueChange={setSearchQuery}, placeholder from t.settings.connections.searchPlaceholder
- DropdownMenuRadioGroup uses ref connectionListRef, onValueChange={choose}, value={activeConnectionId ?? ''}
- When searchable, radio group applies classes 'dt-portal-scrollbar h-48 max-h-[calc(var(--radix-dropdown-menu-content-available-height)-4.5rem)] overflow-y-auto p-1'
- Empty state renders role="status" div with t.settings.connections.noSearchResults
- Each connection rendered as DropdownMenuRadioItem keyed by connection.id with ConnectionLabel child
- Footer DropdownMenuItem calls onConnect and renders ManageGatewaysLabel with t.profiles.connectGateway
- ConnectionMenuProps interface: activeConnection?: DesktopRegistryConnection, compact, iconOnly, pending, title
- ConnectionSwitcherTrigger supports iconOnly mode (compact pop-up trigger for far-left sidebar gateway switch, keeps sidebar width unchanged) with aria-label combining title and activeConnection.label

## Concepts
- Radix UI DropdownMenu
- keyboard navigation in dropdowns
- connection switcher sidebar UI
- accessibility aria-label
- React useRef DOM queries

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx`

_Importance: 3 · Confidence: 1_
