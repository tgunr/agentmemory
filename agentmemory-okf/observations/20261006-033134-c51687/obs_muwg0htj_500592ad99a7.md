---
type: FileRead
title: Read project-scope.ts store module
description: Desktop app project scope state management
resource: agentmemory://observation/obs_muwg0htj_500592ad99a7
tags: ["persistentAtom", "project scope view state", "localStorage persistence", "fileread"]
timestamp: 2026-10-06T08:54:54.772698+00:00
source: agentmemory
session_id: 20261006_033134_c51687
importance: 5
confidence: 1
---
# Summary

Read the project-scope.ts module which manages the "inside a project" view state for the desktop app sidebar. The module uses a persistentAtom backed by localStorage to track whether the user is viewing all projects or a specific project ID. Entering a project also makes it the active project so new chats land there, mirroring profile selection behavior.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/project-scope.ts
- Exports ALL_PROJECTS constant = '__all_projects__'
- Exports $projectScope persistentAtom keyed on 'hermes.desktop.projectScope' with ALL_PROJECTS default
- Exports exitProjectScope() function that resets scope to ALL_PROJECTS
- Project scope is pure view state in localStorage, distinct from durable active-project pointer in projects.db
- Switching profile or connection must leave project scope synchronously before fresh draft resolves cwd

## Concepts
- persistentAtom
- project scope view state
- localStorage persistence

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/project-scope.ts`

_Importance: 5 · Confidence: 1_
