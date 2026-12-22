---
type: file_edit
title: Removed gateway switcher from statusbar items
description: Edit in use-statusbar-items.tsx
resource: agentmemory://observation/obs_mtd5ozq4_f055d143dee8
tags: ["statusbar items", "React JSX component composition", "desktop app UI layout", "file_edit"]
timestamp: 2026-08-28T16:18:42.263877+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 4
confidence: 1
---
# Summary

The statusbar item list no longer includes the gateway switcher entry. This changes desktop statusbar composition and likely removes the gateway switcher from that view; re-read the full file before future edits.

## Facts
- Patch removed a statusbar item object with hidden: !sessionsShowing, id: gateway-switcher, lockedVisible: true, and a render callback for StatusbarGatewaySwitcher.
- The following item now begins directly with className: gatewayRestarting ? undefined : gatewayClassName.
- Patch succeeded; lint was skipped for .tsx; tool warned the file had only been partially read previously.

## Concepts
- statusbar items
- React JSX component composition
- desktop app UI layout

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 4 · Confidence: 1_
