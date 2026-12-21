---
type: Search
title: Search for New Project / newProject references in desktop src
description: Search across apps/desktop/src for New Project|NewProject|newProject, returning 40 matches in 7 files
resource: agentmemory://observation/obs_mwi2n1uu_925b0c028b73
tags: ["new project creation flow", "drag-and-drop placement", "SolidJS store atoms ($ signals)", "consume-once completion signal", "sidebar dialog wiring", "Vitest mocking", "search"]
timestamp: 2026-11-15T16:51:10.753809+00:00
source: agentmemory
session_id: local-239b6a373b9f92d4ebaaaf727b1877f6ec9c3a0f72eeba2184fd3243dc426e32
importance: 5
confidence: 1
---
# Summary

A search for "New Project" naming across the desktop app surfaced the drag-and-drop project creation flow: a drop placement is armed via $newProjectDropPlacement, a consume-once $newProjectSessionRequest signals dialog/session opening, and wiring.tsx opens a new session tile. The results clarify how sidebar buttons, drag handlers, and dialogs interact, useful for modifying or testing the new-project flow.

## Facts
- Search path: /Users/davec/.hermes/hermes-agent/apps/desktop/src; limit 40; total_count 40
- store/projects.ts: line 1231 sets $newProjectSessionRequest with { path: rootPath, placement: input.dropPlacement }; lines 1505-1506 define clearNewProjectDropPlacement() setting $newProjectDropPlacement to null; lines 1641-1656 document $newProjectDropPlacement as last armed drop placement and $newProjectSessionRequest as consume-once completion signal, with NewProjectSessionRequest interface exported
- new-session-drag.ts exports startNewProjectDrag; chrome.tsx imports it along with startNewSessionDrag and type NewSessionSplitHandler, and calls startNewProjectDrag(onNewProjectDrag.onArm, event, { onTap: onPlainClick })
- chrome.tsx documents onNewProjectDrag as the drag handler while the button stays click-only unless onNewProjectDrag is supplied
- project-dialog.tsx reads $newProjectDropPlacement.get() ?? undefined at line 64, calls clearNewProjectDropPlacement() at line 69, and re-passes it at line 181
- app/contrib/wiring.tsx consumes $newProjectSessionRequest at lines 670-688, destructures { path, placement }, sets the atom to null, and calls openNewSessionTile
- sidebar/section-states.tsx exports SidebarBlankState with onNewProject prop wired to a ghost button onClick
- Tests: chrome-section-add-button.test.tsx mocks startNewProjectDrag and asserts it is not called; new-session-drag.test.ts describes startNewProjectDrag as the "New project" + variant sharing the same drop language; project-dialog.test.tsx mocks $newProjectDropPlacement, clearNewProjectDropPlacement, addProjectFolders, createProject, enterProject, and pickProjectFolders

## Concepts
- new project creation flow
- drag-and-drop placement
- SolidJS store atoms ($ signals)
- consume-once completion signal
- sidebar dialog wiring
- Vitest mocking

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/new-session-drag.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/chrome.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/project-dialog.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/contrib/wiring.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/section-states.tsx`

_Importance: 5 · Confidence: 1_
