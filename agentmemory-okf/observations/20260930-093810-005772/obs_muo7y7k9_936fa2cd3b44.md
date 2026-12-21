---
type: file_write
title: Write session context rail component
description: Bottom rail React component unifying gateway, profile, and project pickers
resource: agentmemory://observation/obs_muo7y7k9_936fa2cd3b44
tags: ["React component", "nanostores", "session context store", "dropdown menu", "bottom rail UI", "file_write"]
timestamp: 2026-09-30T14:47:01.828042+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 6
confidence: 1
---
# Summary

A write_file operation created a React component that replaces three separate unlabelled chips with one labeled group carrying gateway, profile, and project. It reads from the shared $sessionContext store and routes all picks through canonical actions, ensuring the rail stays consistent with the sidebar and command center. The component is responsive by construction with truncation, aria-labels, and a narrow popup column.

## Facts
- File write created a TypeScript React component for the application bottom rail
- Component unifies gateway, profile, and project switching into one labeled group with a single popup
- Reads all three values exclusively from $sessionContext store in store/session-context.ts
- Routes picks through canonical actions selectConnection, selectProfile, and switchProject
- Defines interfaces SessionContextField, SessionContextFieldInput, SessionContextFieldCopy
- Exports SESSION_CONTEXT_PLACEHOLDER = '—' for unresolved readouts
- Popup contains connection search, profile list, and project picker under separate group headings
- Trigger aria-label includes all three values so clipped chips remain fully named for screen readers
- Imports from nanostores/react, Radix dropdown-menu, and stores for connections, profiles, projects, session-context

## Concepts
- React component
- nanostores
- session context store
- dropdown menu
- bottom rail UI

## Files
- `app/chat/sidebar/session-context-rail.tsx`

_Importance: 6 · Confidence: 1_
