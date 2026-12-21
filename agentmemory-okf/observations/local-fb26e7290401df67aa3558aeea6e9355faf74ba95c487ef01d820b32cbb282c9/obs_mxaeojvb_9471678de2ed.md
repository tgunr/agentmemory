---
type: Search
title: Find nestProjects usages in desktop src
description: Grep for nestProjects/nestProjects( across desktop app source
resource: agentmemory://observation/obs_mxaeojvb_9471678de2ed
tags: ["project nesting", "project tree hierarchy", "sidebar projects", "code search", "search"]
timestamp: 2026-12-05T12:45:49.079336+00:00
source: agentmemory
session_id: local-fb26e7290401df67aa3558aeea6e9355faf74ba95c487ef01d820b32cbb282c9
importance: 3
confidence: 1
---
# Summary

A code search located the nestProjects function definition in the projects model alongside all its consumers across the desktop sidebar, status bar, sessions section, project dialog, and project menu. The results map where project tree nesting and depth computation are used, useful for understanding hierarchy handling in the project sidebar.

## Facts
- Search pattern: nestProjects|nestProjects\( in /Users/davec/.hermes/hermes-agent/apps/desktop/src returned 15 matches
- Definition found in /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/model.ts line 160: export function nestProjects<T extends { id: string; parent_id?: null | string }>(
- Usages: use-statusbar-items.tsx (line 8 import, line 146 call on projectTree), sessions-section.tsx (line 39 import/export, line 532 depthById Map from nestProjects(projectOverview)), project-dialog.tsx (line 40 import, line 67 parentOptions filtering auto/no-project/connectionId nodes)
- Usages continued: index.tsx (line 169 export, line 1024 nestProjects(orderProjectsByIds(deduped, projectOrderIds)).map(({ project }) => project)), projects/index.ts line 5 re-export, project-menu.tsx line 43 import and line 56 candidates
- Tests in /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/model.test.ts line 3 import, line 80 describe('nestProjects'), line 84 verifies depth using '-'.repeat(depth)

## Concepts
- project nesting
- project tree hierarchy
- sidebar projects
- code search

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/model.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/model.test.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/index.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/project-menu.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/project-dialog.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/sessions-section.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 3 · Confidence: 1_
