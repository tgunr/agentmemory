---
type: discovery
title: Explore project state and store architecture
description: Investigating project scope and project management stores in desktop app
resource: agentmemory://observation/obs_muo0bm0z_99dfaf85dfb9
tags: ["persistent state atom", "Electron architecture", "Vite renderer", "TypeScript build orchestration", "sidebar project tree", "discovery"]
timestamp: 2026-09-30T11:13:30.176407+00:00
source: agentmemory
session_id: 20260930_061238_e12ce3
importance: 5
confidence: 1
---
# Summary

The agent inspected the project's state management and build scripts to understand how project scopes and trees are handled. This reveals a split architecture between a Vite-powered renderer and an Electron main process, utilizing persistent atoms for state.

## Facts
- src/store/project-scope.ts uses persistentAtom for $projectScope with a default value of '__all_projects__'
- src/store/projects.ts manages $projectTree (SidebarProjectTree[]) and functions like goToProject and openProjectCreate
- The project uses a complex build system involving Vite, Electron, and multiple TypeScript configurations (tsconfig.electron.json, tsconfig.e2e.json, etc.)
- Development is split into renderer (Vite) and electron (bundled main) processes

## Concepts
- persistent state atom
- Electron architecture
- Vite renderer
- TypeScript build orchestration
- sidebar project tree

## Files
- `src/store/project-scope.ts`
- `src/store/projects.ts`
- `package.json`

_Importance: 5 · Confidence: 1_
