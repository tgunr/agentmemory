---
type: FileRead
title: Read project-scope store module
description: Dependency-light persistentAtom holding current project scope view state
resource: agentmemory://observation/obs_muo1rb6q_030dfce316c4
tags: ["persistentAtom", "project scope view state", "localStorage state", "profile/gateway reset", "fileread"]
timestamp: 2026-09-30T11:53:42.212173+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 3
confidence: 1
---
# Summary

Read the small project-scope store that backs the sidebar's grouped project view. It holds the currently entered project id or the ALL_PROJECTS sentinel as a persisted atom, and provides exitProjectScope() to return to the overview. It is intentionally dependency-light so profile/gateway stores can reset it synchronously.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/project-scope.ts (26 lines)
- Exports ALL_PROJECTS = '__all_projects__' sentinel for the project overview view
- Exports $projectScope = persistentAtom('hermes.desktop.projectScope', ALL_PROJECTS) with decode/encode normalizing empty strings to ALL_PROJECTS
- Exports exitProjectScope() which sets $projectScope to ALL_PROJECTS
- State is pure view state in localStorage, distinct from durable active-project pointer in projects.db
- Entering a project also makes it active so new chats land there, mirroring profile selection
- Switching profile or connection must reset scope; module kept dependency-light so stores can reset synchronously before a fresh draft resolves cwd

## Concepts
- persistentAtom
- project scope view state
- localStorage state
- profile/gateway reset

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/project-scope.ts`

_Importance: 3 · Confidence: 1_
