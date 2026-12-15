---
type: CommandRun
title: Grep exports in projects.ts
description: Analyzing project state management and utility functions
resource: agentmemory://observation/obs_mwwl6g6m_8e19e75dfa14
tags: ["atom state management", "async/await", "TypeScript interfaces", "project state management", "commandrun"]
timestamp: 2026-11-25T20:38:55.342378+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 4
confidence: 1
---
# Summary

The user ran a grep command to identify all exported functions, constants, and interfaces in store/projects.ts. This provides a high-level map of the project's state management, data fetching, and utility logic.

## Facts
- File contains atom-based state management using $projects, $activeProjectId, and $projectTreeLoading.
- Includes functions for project navigation: enterProject, goToProject, and projectIdForCwd.
- Contains async functions for project synchronization: refreshProjects, refreshProjectTree, and scanAndRecordRepos.
- Defines interfaces: ProfileMovePayload, RepoDiscoveryPolicy, and CreateProjectInput.

## Concepts
- atom state management
- async/await
- TypeScript interfaces
- project state management

## Files
- `apps/desktop/src/store/projects.ts`

_Importance: 4 · Confidence: 1_
