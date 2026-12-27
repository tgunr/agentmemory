---
type: FileRead
title: Read statusbar-visibility.test.tsx
description: Tests for statusbar item visibility toggling via context menu
resource: agentmemory://observation/obs_muo87r0f_e113bd1d7896
tags: ["statusbar visibility", "context menu toggle", "locked visible items", "fileread"]
timestamp: 2026-09-30T14:54:26.941482+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 3
confidence: 1
---
# Summary

Read the first portion of the statusbar visibility test suite. It covers enabling hidden items from the bar's context menu and preventing hiding of locked items like system icons/update pills.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/statusbar-visibility.test.tsx (165 lines, 6015 bytes)
- beforeAll stubs ResizeObserver and menu DOM APIs; afterEach cleans up and resets $statusbarHiddenIds to STATUSBAR_HIDDEN_BY_DEFAULT and $statusbarVisible to true
- Items built via helper with id, label, toggleLabel, variant:'action' plus extras; StatusbarControls rendered inside MemoryRouter
- Context menu opened by pointerDown(button:2) then contextMenu(button:2) on the contentinfo bar
- Test 1: item 'cron' hidden by default; enabling via context menu checkbox removes 'cron' from $statusbarHiddenIds and renders 'Cron' text
- Test 2: lockedVisible items (e.g. 'command-center') cannot be hidden by user

## Concepts
- statusbar visibility
- context menu toggle
- locked visible items

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/statusbar-visibility.test.tsx`

_Importance: 3 · Confidence: 1_
