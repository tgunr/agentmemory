---
type: CommandRun
title: Inspected session-context statusbar item in use-statusbar-items.tsx
description: Terminal grep/sed on desktop app shell hook
resource: agentmemory://observation/obs_mv2qfoxa_208cb8c66dfd
tags: ["statusbar item", "session context", "useStore hook", "Zustand store", "SessionContextRail", "commandrun"]
timestamp: 2026-10-10T18:33:17.035482+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the statusbar items hook to verify how the session-context indicator is gated by sessions pane visibility. It confirmed the item uses sessionsShowing from the $paneVisible('sessions') store, is locked visible, renders SessionContextRail, and consolidated three former switchers into one labeled popup group.

## Facts
- File: src/app/shell/hooks/use-statusbar-items.tsx
- Line 120: const sessionsShowing = useStore($paneVisible('sessions'))
- Line 500: session-context item hidden: !sessionsShowing
- Line 501: id: 'session-context'
- Line 502: lockedVisible: true
- Line 503: render: () => <SessionContextRail />
- Item replaced three separate compact switchers (gateway, profile, project) with one labeled group

## Concepts
- statusbar item
- session context
- useStore hook
- Zustand store
- SessionContextRail

## Files
- `src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 5 · Confidence: 1_
