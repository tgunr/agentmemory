---
type: FileRead
title: Read project-scope store module
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/project-scope.ts
resource: agentmemory://observation/obs_muo1ffrq_99f4c3afaf4c
tags: ["persistentAtom localStorage state", "project scope view state", "store reset synchronization", "fileread"]
timestamp: 2026-09-30T11:44:28.307043+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 4
confidence: 1
---
# Summary

Read the project-scope store module that manages the "you're inside a project" view state for the sidebar project switcher. It uses a persistentAtom to store the current project scope in localStorage, with ALL_PROJECTS as the default showing all projects, and a concrete project id meaning the user has entered that project. The module is kept dependency-light so other stores can synchronously reset the scope when switching profile or connection.

## Facts
- File defines persistentAtom $projectScope keyed by 'hermes.desktop.projectScope' defaulting to ALL_PROJECTS ('__all_projects__')
- Exports exitProjectScope() which resets scope to ALL_PROJECTS
- Module is dependency-light so profile and gateway-switch stores can reset project scope synchronously before fresh draft resolves cwd
- Project scope is pure view state in localStorage, distinct from durable active-project pointer in projects.db
- Entering a project also makes it active so new chats land there, mirroring profile selection behavior

## Concepts
- persistentAtom localStorage state
- project scope view state
- store reset synchronization

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/project-scope.ts`

_Importance: 4 · Confidence: 1_
