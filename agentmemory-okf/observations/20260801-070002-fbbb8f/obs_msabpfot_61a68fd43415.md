---
type: FileRead
title: Read projects.ts store: folder add/delete logic
description: Lines 901-1000 of the desktop app project store (file truncated at 1215 lines)
resource: agentmemory://observation/obs_msabpfot_61a68fd43415
tags: ["Svelte stores", "project management", "optimistic UI updates", "gateway RPC", "rollback on failure", "session handling", "TypeScript", "fileread"]
timestamp: 2026-08-01T12:03:59.784896+00:00
source: agentmemory
session_id: 20260801_070002_fbbb8f
importance: 2
confidence: 1
---
# Summary

The agent read a section of the desktop app's project store to understand how project folders are added and how project deletion is handled with optimistic UI updates. The logic keeps local Svelte state consistent with backend gateway RPC calls and rolls back on failure. This matters for maintaining correct project/session state, especially when deleting a project with an open session.

## Facts
- File is a TypeScript Svelte store at /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts; read offset 901 limit 100, total 1215 lines, 41292 bytes, truncated.
- Folder-adding logic optimistically updates $projects, prepending the new folder and clearing other folders' is_primary when opts.isPrimary is true, also setting primary_path, and updates the matching $projectTree node path; then persistOrRollback wraps gatewayRequest('projects.add_folder', { id, path, label, is_primary }) followed by reconcileProjects().
- deleteProject snapshots projects, captures kickToIntro via openSessionBelongsToProject before removal, removes the project from $projects and $projectTree, clears $activeProjectId if it was active, calls requestFreshSession() when kicking to intro, then persistOrRollback wraps gatewayRequest('projects.delete') and calls refreshProjectTree().
- openSessionBelongsToProject checks $selectedStoredSessionId and finds the session in $sessions using sessionMatchesStoredId, comparing liveSessionProjectId to the target project id.
- ProjectDialogState has mode 'add-folder' | 'create' | 'rename' with optional projectId and name; $projectDialog atom, openProjectCreate, and openProjectRename are defined; openProjectCreate warns with 'sidebar.projects.staleBackend' when $projectsRpcAvailable is false.

## Concepts
- Svelte stores
- project management
- optimistic UI updates
- gateway RPC
- rollback on failure
- session handling
- TypeScript

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`

_Importance: 2 · Confidence: 1_
