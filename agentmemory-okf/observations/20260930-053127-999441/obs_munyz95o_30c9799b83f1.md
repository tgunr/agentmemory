---
type: CommandRun
title: Explored project scope store exports in desktop app
description: Listed project-related store files and grep'd export declarations
resource: agentmemory://observation/obs_munyz95o_30c9799b83f1
tags: ["Zustand persistentAtom", "project scope management", "desktop store layer", "commandrun"]
timestamp: 2026-09-30T10:35:54.009605+00:00
source: agentmemory
session_id: 20260930_053127_999441
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to explore the desktop app's store layer, listing project-related files and extracting export declarations from project-scope.ts and projects.ts. This reveals the project scope management API including persistent atoms for project scope and tree state, plus navigation functions goToProject and openProjectCreate.

## Facts
- Working directory: /Users/davec/.hermes/hermes-agent/apps/desktop/src
- Project-related store files found: layout-dismissed-projects.test.ts, project-scope.ts, projects.test.ts, projects.ts
- store/project-scope.ts exports ALL_PROJECTS constant, $projectScope persistentAtom, exitProjectScope function, $projectTree atom, $projectTreeLoading atom
- store/projects.ts exports goToProject function (line 121) and openProjectCreate function (line 1298)
- Command exit code: 0

## Concepts
- Zustand persistentAtom
- project scope management
- desktop store layer

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/project-scope.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`

_Importance: 5 · Confidence: 1_
