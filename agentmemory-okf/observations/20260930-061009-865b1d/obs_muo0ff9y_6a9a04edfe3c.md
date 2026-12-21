---
type: FileRead
title: Read projects.ts: new-session cwd resolution and project lookup logic
description: sed -n 120,260p of apps/desktop/src/store/projects.ts (output truncated)
resource: agentmemory://observation/obs_muo0ff9y_6a9a04edfe3c
tags: ["project scope atom", "new session cwd resolution", "worktree path matching", "longest path prefix match", "sidebar project navigation", "detached draft session", "fileread"]
timestamp: 2026-09-30T11:16:28.051774+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 3
confidence: 1
---
# Summary

The read exposed the core project-scope logic in the desktop app's projects store: a new session's cwd is derived from $projectScope (Home returns empty to stay detached, a specific project returns its root cwd, otherwise the configured default dir), and entering a project only moves the live workspace for fresh drafts, never for stored sessions. Project ownership of a cwd is resolved by longest-path matching that includes worktree-lane paths, documented with several issue references explaining the historical bugs these rules prevent.

## Facts
- goToProject(id, options?: { newSession?: boolean }) sets sidebar agents grouped (setSidebarAgentsGrouped(true)), calls enterProject(id), and only when options.newSession is true starts a session: resolves cwd via projectRootCwd on the matching $projectTree node, then requestStartWorkSession(cwd, undefined, { openTab: true }) if cwd exists, else requestFreshSession().
- resolveNewSessionCwd() priority: (1) if $projectScope === NO_PROJECT_ID (Home bucket) return '' so new chat stays detached; (2) if scope !== ALL_PROJECTS, return projectRootCwd of the scoped node if found; (3) otherwise return workspaceCwdForNewSession() (configured default project dir).
- A bare new chat never inherits the sticky remembered cwd (issues #57911 / #84220), fixing new chats landing in a home-dir fallback from a resumed session (#71873, #80213, #77496).
- followEnteredProjectCwd(cwd) trims target and returns early if empty, if $selectedStoredSessionId is set (stored conversation keeps its cwd), or if target === $currentCwd.get(); otherwise calls setCurrentCwd(target). Entering a project is a scope switch, not a workspace move, to avoid re-pointing Files/Review and the composer Git context (issue #72772).
- projectIdForCwd(cwd) does a longest-path-match across $projectTree: for each project it considers project.path plus every repo.path and repo.groups[].path (worktree lanes, e.g. a sibling repo-retry living outside the repo root), matching via isUnderPath(p, cwd) and keeping the longest p; returns null if no project covers it (will appear as a fresh auto-project on next tree refresh).
- There is also a helper returning the display NAME of the explicit named project owning a cwd (longest path match), or null; it skips auto-projects and the synthetic Home bucket so sessions keep the cwd-leaf label, matching backend `_project_info_for_cwd` which only resolves projects.db rows (source truncated).

## Concepts
- project scope atom
- new session cwd resolution
- worktree path matching
- longest path prefix match
- sidebar project navigation
- detached draft session

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`

_Importance: 3 · Confidence: 1_
