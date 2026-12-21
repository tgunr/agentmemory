---
type: CommandRun
title: Traced sidebar project scoping flow via grep searches
description: Searched projectScope usage in sidebar and ALL_PROJECTS definition in project-scope.ts
resource: agentmemory://observation/obs_muwg0eab_8504e049dace
tags: ["project scope atom", "sidebar project grouping", "persistentAtom", "commandrun"]
timestamp: 2026-10-06T08:54:50.191379+00:00
source: agentmemory
session_id: 20261006_033134_c51687
importance: 5
confidence: 1
---
# Summary

Grep searches identified the files participating in the sidebar's active-project scoping flow and located the ALL_PROJECTS constant and $projectScope atom definition in project-scope.ts. This establishes where project grouping state lives and which components consume it.

## Facts
- projectScope is used in index.tsx, chat-sidebar.integration.test.tsx, and project-dropdown-switcher.tsx under app/chat/sidebar
- ALL_PROJECTS constant equals '__all_projects__' defined in store/project-scope.ts line 15
- $projectScope is a persistentAtom keyed by PROJECT_SCOPE_KEY, defaulting to ALL_PROJECTS, initialized to ALL_PROJECTS on line 25

## Concepts
- project scope atom
- sidebar project grouping
- persistentAtom

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/chat-sidebar.integration.test.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/project-scope.ts`

_Importance: 5 · Confidence: 1_
