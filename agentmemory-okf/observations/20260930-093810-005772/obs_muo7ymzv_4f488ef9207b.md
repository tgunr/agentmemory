---
type: FileRead
title: Read session-context-rail.tsx dropdown menu implementation
description: Lines 210-279 of 411 in desktop shell session context rail component
resource: agentmemory://observation/obs_muo7ymzv_4f488ef9207b
tags: ["React dropdown menu component", "session context switching", "project scope management", "TypeScript", "session-context-rail", "fileread"]
timestamp: 2026-09-30T14:47:21.832036+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 4
confidence: 1
---
# Summary

Read a portion of the session-context-rail.tsx React component, which implements a dropdown menu for session context switching. The code handles profile selection, project switching with haptic feedback and error handling for unavailable projects, and renders a toolbar button with session context chips plus a searchable dropdown menu for gateways.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/session-context-rail.tsx
- File is 411 lines, 16779 bytes; read showed lines 210-279 (truncated, hint to use offset=280)
- chooseProject function triggers haptic feedback on selection, handles ALL_PROJECTS constant to exit project scope, calls switchProject with { newSession: true }
- Project switch errors with reason 'unavailable' show a notification using copy.projectsUnavailable
- Component renders a DropdownMenu with a Button trigger containing SessionContextChip elements mapped from fields array, each with first, key, and pending props
- Button uses aria-busy bound to pendingConnectionId !== null || undefined and variant="ghost", size="xs"
- DropdownMenuContent includes a gateway label section with Codicon server icon and an optional DropdownMenuSearch when searchable is true
- Uses copy object for localized labels including copy.title, copy.summaryLabel, copy.searchGateways, copy.gateway

## Concepts
- React dropdown menu component
- session context switching
- project scope management
- TypeScript
- session-context-rail

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/session-context-rail.tsx`

_Importance: 4 · Confidence: 1_
