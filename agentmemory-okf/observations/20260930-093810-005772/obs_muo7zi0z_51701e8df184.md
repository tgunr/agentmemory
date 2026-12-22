---
type: FileRead
title: Read end of use-statusbar-items.tsx hook file
description: Lines 765-776 showing StatusbarGatewaySwitcher component and hook return
resource: agentmemory://observation/obs_muo7zi0z_51701e8df184
tags: ["React custom hook", "useNavigate", "statusbar items", "ConnectionSwitcher", "fileread"]
timestamp: 2026-09-30T14:48:02.047982+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 2
confidence: 1
---
# Summary

Read the final lines of use-statusbar-items.tsx, revealing the end of a custom React hook that returns leftStatusbarItems and statusbarItems, followed by a StatusbarGatewaySwitcher component that uses useNavigate to redirect to the connections settings tab when connecting.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx
- Total lines: 776, file size: 31045 bytes
- Line 765 shows array spread combining extraRightItems and coreRightStatusbarItems
- Line 766 shows dependency array [coreRightStatusbarItems, extraRightItems]
- Line 769 returns { leftStatusbarItems, statusbarItems } from the custom hook
- Line 772 defines StatusbarGatewaySwitcher function component
- Line 773 uses useNavigate hook from React Router
- Line 775 renders ConnectionSwitcher compact with onConnect navigating to settings connections tab

## Concepts
- React custom hook
- useNavigate
- statusbar items
- ConnectionSwitcher

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 2 · Confidence: 1_
