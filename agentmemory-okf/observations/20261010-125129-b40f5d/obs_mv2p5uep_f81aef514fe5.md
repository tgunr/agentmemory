---
type: CommandRun
title: Statusbar switcher and sidebar header inspection
description: Search in apps/desktop/src and inspect sidebar header lines 1850-1930
resource: agentmemory://observation/obs_mv2p5uep_f81aef514fe5
tags: ["statusbar items", "sidebar header actions", "project scope", "session read acknowledgement", "drag-and-drop", "commandrun"]
timestamp: 2026-10-10T17:57:37.965805+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 3
confidence: 1
---
# Summary

This investigation checked whether statusbar profile and project switchers exist and how the chat sidebar header handles project scopes and read acknowledgement. Only the gateway switcher implementation was found, while the sidebar excerpt shows scoped project actions and a mark-all-read flow. This helps avoid adding duplicate switcher components or misplacing header controls.

## Facts
- Search under apps/desktop/src for StatusbarGatewaySwitcher, StatusbarProfileSwitcher, and StatusbarProject in *.tsx and *.ts files found only StatusbarGatewaySwitcher.
- In app/shell/hooks/use-statusbar-items.tsx, line 501 renders StatusbarGatewaySwitcher and line 786 defines the function StatusbarGatewaySwitcher.
- No matches for StatusbarProfileSwitcher or StatusbarProject were reported.
- In app/chat/sidebar/index.tsx lines 1850-1930, the sidebar header includes a mark-all-read Button that calls markAllSessionsRead and ackAllSessionsRead when unreadCount is nonzero.
- Project-scoped header actions include StartWorkButton when enteredProject.path exists, ProjectMenu with isActive, onExitScope, project, and scoped props, and an exitProjectScope button using Codicon list-unordered.
- The flat-list add button is described as a drag source for creating sessions or projects through project-drag and drop behavior.

## Concepts
- statusbar items
- sidebar header actions
- project scope
- session read acknowledgement
- drag-and-drop

## Files
- `./app/shell/hooks/use-statusbar-items.tsx`
- `./app/chat/sidebar/index.tsx`

_Importance: 3 · Confidence: 1_
