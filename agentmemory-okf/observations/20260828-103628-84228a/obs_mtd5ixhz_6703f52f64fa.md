---
type: FileRead
title: Read end of use-statusbar-items.tsx hook
description: Lines 560-623 of status bar hook and StatusbarGatewaySwitcher component
resource: agentmemory://observation/obs_mtd5ixhz_6703f52f64fa
tags: ["React hooks", "useMemo", "status bar items", "TypeScript", "fileread"]
timestamp: 2026-08-28T16:13:59.443775+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 3
confidence: 1
---
# Summary

Read the tail of use-statusbar-items.tsx showing how core and extra statusbar items are composed via useMemo, plus the StatusbarGatewaySwitcher component that navigates to connection settings. This reveals the statusbar item structure and dependency arrays used by the hook.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx
- Read offset 560, limit 160; total lines 623, file size 23876 bytes
- Right statusbar items include session timer (LiveDuration), approval mode item, terminal toggle, client/backend version items
- leftStatusbarItems = [...coreLeftStatusbarItems, ...extraLeftItems] via useMemo
- statusbarItems = [...extraRightItems, ...coreRightStatusbarItems] via useMemo
- StatusbarGatewaySwitcher component uses useNavigate to route to SETTINGS_ROUTE?tab=connections

## Concepts
- React hooks
- useMemo
- status bar items
- TypeScript

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 3 · Confidence: 1_
