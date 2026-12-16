---
type: FileRead
title: Read statusbar items hook
description: Inspecting use-statusbar-items.tsx implementation
resource: agentmemory://observation/obs_mtd4mg5o_d62e8f3fcac4
tags: ["React hooks", "useMemo", "UI statusbar management", "conditional rendering", "fileread"]
timestamp: 2026-08-28T15:48:43.976698+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 3
confidence: 1
---
# Summary

The file content was read to understand how statusbar items are constructed and managed within the desktop application shell. This provides context on the visibility logic for UI elements like the terminal, session timer, and gateway switcher.

## Facts
- The hook manages statusbar items including session timers, approval mode, terminal toggles, and version info.
- Statusbar items are split into leftStatusbarItems and statusbarItems (right-side).
- Uses useMemo to derive item lists based on gatewayState, chatOpen, terminalShowing, and session status.
- Includes a StatusbarGatewaySwitcher component that navigates to connection settings.

## Concepts
- React hooks
- useMemo
- UI statusbar management
- conditional rendering

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 3 · Confidence: 1_
