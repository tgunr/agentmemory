---
type: CommandRun
title: Grep project tree state in desktop projects store
description: Searched src/store/projects.ts for project tree atoms and ProjectTreeNode type
resource: agentmemory://observation/obs_muo126dm_9895d63fe78a
tags: ["Zustand/valtio state atoms", "Project tree state management", "Desktop app store", "commandrun"]
timestamp: 2026-09-30T11:34:09.608367+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

Explored the desktop app's project store to locate project tree state atoms, loading flags, and the ProjectTreeNode type definition. Found the key state atoms ($projectTree, $projectTreeLoading, $activeProjectId) and helpers, but the ProjectTreeNode interface/type was not found in the searched output.

## Facts
- Command ran in ~/.hermes/hermes-agent/apps/desktop
- src/store/projects.ts defines $projects atom (line 57), $activeProjectId atom (line 58)
- $projectTree atom typed as SidebarProjectTree[] at line 64; $projectTreeLoading boolean atom at line 65
- NO_PROJECT_ID constant at line 8; $projectsRpcAvailable atom at line 74; $reposScanning atom at line 91
- setActiveProject called at line 104; projectRootCwd helper at lines 112-113
- Scope checked against NO_PROJECT_ID at line 157
- Second grep for ProjectTreeNode interface/type returned no visible matches in output

## Concepts
- Zustand/valtio state atoms
- Project tree state management
- Desktop app store

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`

_Importance: 5 · Confidence: 1_
