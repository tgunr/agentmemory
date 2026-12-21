---
type: Search
title: Found moveSessionToProject usage across session drag and sidebar files
description: grep for moveToProject/moveSessionToProject in Hermes desktop src
resource: agentmemory://observation/obs_mxw05ahu_ade721f6edd7
tags: ["drag and drop session to project", "moveSessionToProject", "projects store", "search"]
timestamp: 2026-12-20T15:29:51.714195+00:00
source: agentmemory
session_id: local-8a11112dc285cc470846ba21763d715ff5fbd0babcca6a98c6a52ba34643e614
importance: 5
confidence: 1
---
# Summary

A code search located all references to the move-to-project feature in the Hermes desktop app. The core logic lives in session-drag.ts, which handles dragging a session row onto a project and invokes moveSessionToProject from the projects store. The sidebar session-actions-menu.tsx exposes the same action via a menu item labeled "Move to project". Multiple test files mock and assert the moveSessionToProject function.

## Facts
- Command searched .ts and .tsx files under ~/.hermes/hermes-agent/apps/desktop/src for moveToProject|moveSessionToProject, excluding i18n
- session-actions-menu.tsx imports moveSessionToProject and calls it at line 300 with (sessionId, node.id, profile); renders t.sidebar.projects.moveToProject label at line 871
- session-drag.ts imports moveSessionToProject and projectIdForCwd from @/store/projects and implements drag-to-project logic with a local moveToProject variable
- session-drag.ts calls void moveSessionToProject(payload.id, moveToProject, payload.profile) at line 391 after a drag completes
- Test files mock moveSessionToProject via vi.fn(); session-drag.test.ts asserts it is called with ('dragged', 'proj-a', 'default')

## Concepts
- drag and drop session to project
- moveSessionToProject
- projects store

## Files
- `app/chat/session-drag.ts`
- `app/chat/session-drag.test.ts`
- `app/chat/sidebar/session-actions-menu.tsx`
- `app/chat/sidebar/session-actions-menu.test.tsx`
- `app/chat/sidebar/session-row-actions.test.tsx`
- `app/chat/sidebar/session-row-rename-drag.test.tsx`

_Importance: 5 · Confidence: 1_
