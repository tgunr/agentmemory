---
type: CommandRun
title: Inspected session-actions-menu.tsx imports and MoveToProjectItems logic
description: Searched symbol usage and viewed function/menu blocks in chat sidebar
resource: agentmemory://observation/obs_mxiws2is_94bf9c3a287b
tags: ["React component", "sidebar menu", "session management", "project tree", "useEffect", "Codicon", "i18n", "commandrun"]
timestamp: 2026-12-11T11:34:35.716695+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

Ran a grep/sed inspection of session-actions-menu.tsx to map symbol usage and review the MoveToProjectItems component and its surrounding menu sub-block. The output confirms the component imports React hooks, Codicon, and i18n, and shows that MoveToProjectItems refreshes the project tree on mount to handle flat sidebar warm-up timing. The menu sub-block conditionally renders portal vs non-portal move-to-project items.

## Facts
- File: apps/desktop/src/app/chat/sidebar/session-actions-menu.tsx
- triggerHaptic imported from '@/lib/haptics' at line 30, used at line 298
- sessionMatchesStoredId imported at line 74, used at lines 152 and 249
- $sessions imported at line 69, used at line 249 to find session by stored ID
- useEffect imported at line 3, used at line 284 inside MoveToProjectItems
- Codicon imported from '@/components/ui/codicon', used at line 399
- useI18n imported from '@/i18n', used at line 247
- MoveToProjectItems filters $projectTree nodes excluding current project and no-project nodes, refreshes tree via useEffect on mount
- Menu sub block renders kit.Sub with folder Codicon and moveToProject label, choosing PortalMoveToProjectItems or MoveToProjectItems based on portal flag

## Concepts
- React component
- sidebar menu
- session management
- project tree
- useEffect
- Codicon
- i18n

## Files
- `apps/desktop/src/app/chat/sidebar/session-actions-menu.tsx`

_Importance: 5 · Confidence: 1_
