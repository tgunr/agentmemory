---
type: FileRead
title: connection-switcher.tsx read (lines 58-127)
description: React TypeScript component for switching chat connections
resource: agentmemory://observation/obs_muo8coap_03cc863d891b
tags: ["React hooks", "useEffect", "connection switching", "DropdownMenu", "TypeScript", "haptic feedback", "fileread"]
timestamp: 2026-09-30T14:58:16.703640+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 5
confidence: 1
---
# Summary

Read the middle section of connection-switcher.tsx, revealing a React component that manages a connection-switcher dropdown with search filtering, Escape-key closing, scroll-to-selected behavior, and connection selection logic including local device permission requests and error handling.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx
- Total lines: 288; read lines 58-127 (truncated, offset=128 to continue)
- File size: 10113 bytes; not binary, not image, not found=false
- Component filters connections by search query when searchable is true
- useEffect scrolls to aria-checked=true element when menu opens and search is active
- useEffect adds window keydown listener for Escape to close menu and clear search
- Returns null when connections.length <= 1
- choose() triggers haptic, optionally requests local device approval for local connections, then calls selectConnection with error notification
- JSX renders a DropdownMenu group with aria-busy bound to pendingConnectionId

## Concepts
- React hooks
- useEffect
- connection switching
- DropdownMenu
- TypeScript
- haptic feedback

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx`

_Importance: 5 · Confidence: 1_
