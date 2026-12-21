---
type: FileRead
title: Read connection-switcher.tsx dropdown menu implementation
description: Lines 171-262 of chat sidebar connection switcher component
resource: agentmemory://observation/obs_mtd5iwe2_9e26b8a593b8
tags: ["React dropdown menu", "keyboard navigation", "connection switcher", "fileread"]
timestamp: 2026-08-28T16:13:58.005968+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 3
confidence: 1
---
# Summary

Read the connection-switcher.tsx file to inspect the dropdown menu implementation for switching desktop connections. The read captured the searchable dropdown content with keyboard navigation, empty state handling, and the trigger button component definition.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx
- Lines 171-247 render DropdownMenuContent with search input, connection radio group, and gateway menu item
- ArrowDown focuses first connection, ArrowUp focuses last connection in the radio group
- ConnectionMenuProps interface defined at line 249 with activeConnection, compact, pending, title fields
- ConnectionSwitcherTrigger component defined at line 256 renders an aria-labeled Button trigger

## Concepts
- React dropdown menu
- keyboard navigation
- connection switcher

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx`

_Importance: 3 · Confidence: 1_
