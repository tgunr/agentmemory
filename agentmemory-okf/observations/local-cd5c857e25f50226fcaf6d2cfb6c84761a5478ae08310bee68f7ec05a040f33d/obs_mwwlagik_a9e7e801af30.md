---
type: CommandRun
title: Search for pickProjectFolders usage
description: grep command to locate non-exported occurrences of pickProjectFolders
resource: agentmemory://observation/obs_mwwlagik_a9e7e801af30
tags: ["grep search", "TypeScript usage", "unit testing mocks", "commandrun"]
timestamp: 2026-11-25T20:42:02.396609+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 3
confidence: 1
---
# Summary

The agent ran a grep command to find where `pickProjectFolders` is defined or utilized within the desktop application source. This helps identify the function's implementation location and its integration within the project dialog and project store logic.

## Facts
- Function `pickProjectFolders` is used in `project-dialog.tsx` at line 139.
- Usage found in `app/chat/sidebar/project-dialog.test.tsx` and `store/projects.test.ts`.
- The function takes an optional path argument: `pickProjectFolders(mode === 'create' ? parent?.path : undefined)`.

## Concepts
- grep search
- TypeScript usage
- unit testing mocks

## Files
- `apps/desktop/src/app/chat/sidebar/project-dialog.tsx`
- `apps/desktop/src/app/chat/sidebar/project-dialog.test.tsx`
- `apps/desktop/src/store/projects.test.ts`

_Importance: 3 · Confidence: 1_
