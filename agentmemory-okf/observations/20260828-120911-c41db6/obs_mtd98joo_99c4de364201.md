---
type: FileRead
title: Read connection-switcher.tsx render section
description: Connection switcher dropdown UI around lines 130-164
resource: agentmemory://observation/obs_mtd98joo_99c4de364201
tags: ["React component", "Dropdown menu", "Connection switcher", "Accessibility", "Tailwind CSS", "fileread"]
timestamp: 2026-08-28T17:57:53.446596+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 2
confidence: 1
---
# Summary

This is a routine read of the connection switcher component's render section. It shows the accessible dropdown group, pending-state handling, responsive width classes, and trigger/content wiring for switching connections.

## Facts
- File path is /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx and has 335 total lines.
- Lines 130-134 call selectConnection(connectionId) and notify on failure.
- The rendered group container has aria-busy set when pendingConnectionId is not null and an aria-label from connections title text.
- Container classes are min-w-20 shrink overflow-hidden, with compact using h-full max-w-40 and non-compact using max-w-72.
- DropdownMenu is controlled by menuOpen and clears searchQuery when closed.
- DropdownMenuTrigger renders ConnectionSwitcherTrigger with activeConnection, compact, iconOnly, pending, and title props.
- DropdownMenuContent starts at line 163 with align set to start.

## Concepts
- React component
- Dropdown menu
- Connection switcher
- Accessibility
- Tailwind CSS

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx`

_Importance: 2 · Confidence: 1_
