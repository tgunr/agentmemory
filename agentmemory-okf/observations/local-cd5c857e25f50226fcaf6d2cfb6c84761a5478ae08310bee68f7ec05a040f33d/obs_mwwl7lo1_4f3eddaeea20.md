---
type: CommandRun
title: Inspect projects/index.ts exports
description: Reading the public API surface of the chat sidebar projects module
resource: agentmemory://observation/obs_mwwl7lo1_4f3eddaeea20
tags: ["TypeScript exports", "React hooks", "sidebar component architecture", "commandrun"]
timestamp: 2026-11-25T20:39:49.105309+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 3
confidence: 0.9
---
# Summary

The user executed a sed command to inspect the first 12 lines of projects/index.ts. This reveals the public interface of the sidebar projects module, including models, hooks, and UI components.

## Facts
- File location: apps/desktop/src/app/chat/sidebar/projects/index.ts
- Exports include: EnteredProjectContent, enteredProjectLiveRows, orderProjectsByIds, PROJECT_PREVIEW_COUNT, projectTreeCwd, sortProjectsForOverview, useRepoWorktreeMap, ProjectBackRow, ProjectOverviewRow, and ProjectMenu

## Concepts
- TypeScript exports
- React hooks
- sidebar component architecture

## Files
- `apps/desktop/src/app/chat/sidebar/projects/index.ts`

_Importance: 3 · Confidence: 0.9_
