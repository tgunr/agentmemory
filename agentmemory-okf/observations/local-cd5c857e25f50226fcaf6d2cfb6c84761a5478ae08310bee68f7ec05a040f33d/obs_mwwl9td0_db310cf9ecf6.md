---
type: CommandRun
title: Search project folder selection logic
description: Analyzing folder picking and project scope management
resource: agentmemory://observation/obs_mwwl9td0_db310cf9ecf6
tags: ["multi-select folder picking", "persistent state", "de-duplication logic", "project scope", "commandrun"]
timestamp: 2026-11-25T20:41:32.388559+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 5
confidence: 1
---
# Summary

The agent searched for the implementation of project folder selection and scope management. It identified how folders are picked via desktop dialogs and how they are added to existing projects without duplicates.

## Facts
- pickProjectFolders in store/projects.ts uses selectDesktopPaths with multiple: true
- addProjectFolders handles de-duplication using a Set of existing paths
- project-dialog.tsx uses pickProjectFolders to handle multi-select folder picking
- $projectScope is a persistentAtom defined in store/project-scope.ts

## Concepts
- multi-select folder picking
- persistent state
- de-duplication logic
- project scope

## Files
- `apps/desktop/src/store/projects.ts`
- `apps/desktop/src/app/chat/sidebar/project-dialog.tsx`
- `apps/desktop/src/store/project-scope.ts`

_Importance: 5 · Confidence: 1_
