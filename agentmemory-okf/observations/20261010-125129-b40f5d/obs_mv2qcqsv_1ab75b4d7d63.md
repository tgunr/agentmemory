---
type: Search
title: Located session context rail wiring in status bar and store
description: Grep across desktop app shell, i18n, and session-context store; plugin contributions file missing
resource: agentmemory://observation/obs_mv2qcqsv_1ab75b4d7d63
tags: ["React component rendering in status bar", "session context store", "project scope state", "i18n labels", "grep code navigation", "search"]
timestamp: 2026-10-10T18:30:59.499324+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 3
confidence: 1
---
# Summary

The investigation traced how the session context rail is wired into the desktop status bar, confirmed it reads from the $sessionContext store, and identified related project scope state. The plugin contributions file was absent, limiting that part of the check. This establishes the key files and store relationships for further edits to session context UI or behavior.

## Facts
- src/app/shell/hooks/use-statusbar-items.tsx line 10 imports SessionContextRail from '@/app/shell/session-context-rail'; line 503 renders it via render: () => <SessionContextRail /> with toggleLabel: copy.toggleSessionContext.
- src/app/shell/session-context-rail.tsx imports $sessionContext, type SessionContext, and switchProject from '@/store/session-context'; defines sessionContextFields at line 119 and SessionContextRail component at line 158, reading context via useStore($sessionContext) at line 161.
- src/i18n/en.ts line 4274 defines toggleSessionContext: 'Session context' and line 4277 starts a sessionContext object for t.shell.statusbar.sessionContext.
- src/store/session-context.ts imports $projectScope from '@/store/project-scope' plus $activeProjectId, $projectTree, $projectTreeLoading, and $projectsRpcAvailable; comments describe $projectScope as what the sidebar shows and $activeProjectId as the active project.
- ~/.hermes/plugins/contributions.json does not exist (missing), so plugin root contributions could not be inspected.

## Concepts
- React component rendering in status bar
- session context store
- project scope state
- i18n labels
- grep code navigation

## Files
- `src/app/shell/hooks/use-statusbar-items.tsx`
- `src/app/shell/session-context-rail.tsx`
- `src/i18n/en.ts`
- `src/store/session-context.ts`

_Importance: 3 · Confidence: 1_
