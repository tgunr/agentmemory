---
type: Search
title: Search for project creation logic
description: Grep results for "New project" and "createProject" across the codebase
resource: agentmemory://observation/obs_mwi2nhnr_b1b88c23c68b
tags: ["drag-and-drop project creation", "project management store", "TypeScript", "localization i18n", "search"]
timestamp: 2026-11-15T16:51:31.234450+00:00
source: agentmemory
session_id: local-239b6a373b9f92d4ebaaaf727b1877f6ec9c3a0f72eeba2184fd3243dc426e32
importance: 5
confidence: 1
---
# Summary

The agent searched for references to project creation to understand the implementation. The search revealed that `createProject` is a core store function and that a significant portion of the logic involves a "drag-and-drop" mechanism for initiating new projects.

## Facts
- The `createProject` function is defined in `store/projects.ts` (line 1145).
- Project creation UI components are located in `app/chat/sidebar/project-dialog.tsx` and `app/chat/sidebar/index.tsx`.
- The "New project" drag-and-drop logic is heavily integrated into `store/projects.ts` and `app/chat/new-session-drag.ts`.
- Localization strings for project creation are in `i18n/en_projects.ts`.

## Concepts
- drag-and-drop project creation
- project management store
- TypeScript
- localization i18n

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/project-dialog.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/new-session-drag.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en_projects.ts`

_Importance: 5 · Confidence: 1_
