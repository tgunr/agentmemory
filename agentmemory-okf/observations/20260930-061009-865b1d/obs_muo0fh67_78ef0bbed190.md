---
type: CommandRun
title: Grep project store functions in desktop app
description: Searched src/store/projects.ts for project management function usages
resource: agentmemory://observation/obs_muo0fh67_78ef0bbed190
tags: ["project store state management", "refreshProjectTree", "setActiveProject", "commandrun"]
timestamp: 2026-09-30T11:16:30.507981+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

Ran a grep command to locate usages of setActiveProject, refreshProjectTree, and fetchProjects in the desktop app's project store. This helps understand how project state is managed and refreshed across the application.

## Facts
- File searched: ~/.hermes/hermes-agent/apps/desktop/src/store/projects.ts
- setActiveProject defined at line 1274
- refreshProjectTree defined at line 496; refreshProjectTreeOn at line 443; refreshProjectTreeAcrossProfiles at line 514
- refreshProjectTree called at lines 266, 640, 732, 998, 1271, 1559, and others
- setActiveProject called at line 104

## Concepts
- project store state management
- refreshProjectTree
- setActiveProject

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`

_Importance: 5 · Confidence: 1_
