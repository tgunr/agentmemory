---
type: FileRead
title: Read profile-switcher.tsx imports section (lines 1-60)
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-switcher.tsx
resource: agentmemory://observation/obs_mtd6fugo_b247a18ec98e
tags: ["drag and drop (dnd-kit)", "profile switching UI", "React TypeScript component", "fileread"]
timestamp: 2026-08-28T16:39:35.156687+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 5
confidence: 1
---
# Summary

Read the first 60 lines of profile-switcher.tsx, a large React component (1359 lines) implementing a profile switcher sidebar with drag-and-drop reordering via dnd-kit. The file imports profile management functions from @/hermes, connection sorting utilities, profile color theming, and various UI primitives. Content was truncated and requires offset=61 to continue reading.

## Facts
- File has 1359 total lines, 51812 bytes; read was truncated at line 60
- Uses @dnd-kit/core and @dnd-kit/sortable for drag-and-drop reordering
- Imports ProfileScope type from @/api/client
- Imports getProfileSoul and updateProfileSoul from @/hermes
- Imports sortConnectionsForDisplay from @/lib/connection-display
- Imports profile color utilities (PROFILE_SWATCHES, profileColorSoft, resolveProfileColor) from @/lib/profile-color
- Imports reorder haptics and transition constants from @/lib/reorder
- Uses @nanostores/react useStore and react-router useNavigate
- Imports many shadcn/ui components: Button, ContextMenu, DropdownMenu, Dialog, Popover, Tooltip

## Concepts
- drag and drop (dnd-kit)
- profile switching UI
- React TypeScript component

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-switcher.tsx`

_Importance: 5 · Confidence: 1_
