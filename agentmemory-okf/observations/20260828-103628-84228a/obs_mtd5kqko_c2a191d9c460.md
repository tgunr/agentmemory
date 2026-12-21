---
type: FileRead
title: Read use-statusbar-items.tsx lines 404-428
description: Statusbar hook file showing command center, gateway-switcher, and gateway-health menu items
resource: agentmemory://observation/obs_mtd5kqko_c2a191d9c460
tags: ["React hooks", "statusbar UI items", "menu item configuration", "fileread"]
timestamp: 2026-08-28T16:15:23.781313+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 3
confidence: 1
---
# Summary

Read a truncated section of the use-statusbar-items hook showing statusbar menu item definitions for command center, gateway switcher, and gateway health indicator. The file is 623 lines total and the read was cut off at line 428, with a hint to continue at offset 429.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx
- Total lines: 623; file size: 23876 bytes
- Read offset 404, limit 25; showed lines 404-428, truncated
- Hint: use offset=429 to continue reading
- Lines 404-408 define a command center action item with toggleCommandCenter, title, toggleLabel, variant='action'
- Lines 409-414 define a gateway-switcher item with hidden: !sessionsShowing, lockedVisible: true, render: () => <StatusbarGatewaySwitcher />
- Lines 415-429 define a gateway-health item with dynamic icon (GlyphSpinner, Activity, or AlertCircle) based on gatewayRestarting and inferenceReady states

## Concepts
- React hooks
- statusbar UI items
- menu item configuration

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 3 · Confidence: 1_
