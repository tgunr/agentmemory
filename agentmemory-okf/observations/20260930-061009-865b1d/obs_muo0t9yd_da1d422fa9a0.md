---
type: FileRead
title: Read project-scope.ts store module
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/project-scope.ts
resource: agentmemory://observation/obs_muo0t9yd_da1d422fa9a0
tags: ["persistentAtom", "project scope", "localStorage state", "store reset synchronization", "fileread"]
timestamp: 2026-09-30T11:27:14.337193+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

Read the project scope store which manages the "inside a project" view state via localStorage-backed persistentAtom. It acts as a project switcher mirroring profile scope, with ALL_PROJECTS showing the project overview and concrete ids scoping to a single project's worktrees/branches/sessions. Entering a project also makes it active so new chats land there. The module is kept dependency-light so profile/gateway stores can reset scope synchronously across backend switches.

## Facts
- File defines persistentAtom $projectScope with key 'hermes.desktop.projectScope' and default ALL_PROJECTS ('__all_projects__')
- Project scope is pure view state in localStorage, distinct from durable active-project pointer in projects.db
- Project ids belong to ONE backend's projects.db; switching profile or connection must reset the scope
- Module is dependency-light so other stores can reset scope synchronously before fresh draft resolves cwd
- exitProjectScope() resets $projectScope to ALL_PROJECTS

## Concepts
- persistentAtom
- project scope
- localStorage state
- store reset synchronization

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/project-scope.ts`

_Importance: 5 · Confidence: 1_
