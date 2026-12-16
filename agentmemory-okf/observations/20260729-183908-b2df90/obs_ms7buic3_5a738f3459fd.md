---
type: FileRead
title: Inspect projects.ts store logic
description: Reading project management functions in desktop app
resource: agentmemory://observation/obs_ms7buic3_5a738f3459fd
tags: ["optimistic UI updates", "Svelte stores", "state rollback pattern", "project management", "fileread"]
timestamp: 2026-07-30T09:44:37.966872+00:00
source: agentmemory
session_id: 20260729_183908_b2df90
importance: 5
confidence: 1
---
# Summary

The user examined the implementation of project management in the desktop application's store. This reveals the optimistic update patterns and the logic used to maintain synchronization between the local cache and the backend gateway.

## Facts
- The file contains functions for project CRUD operations: createProject, addProjectFolder, and deleteProject.
- addProjectFolder uses optimistic UI updates by updating $projects and $projectTree Svelte stores before calling the gateway.
- deleteProject includes logic to check if the current session belongs to the project being deleted via openSessionBelongsToProject.
- State management uses a snapshot/rollback pattern via persistOrRollback for consistency.

## Concepts
- optimistic UI updates
- Svelte stores
- state rollback pattern
- project management

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`

_Importance: 5 · Confidence: 1_
