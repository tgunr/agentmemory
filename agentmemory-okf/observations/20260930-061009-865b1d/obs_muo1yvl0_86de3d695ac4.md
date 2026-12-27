---
type: CommandRun
title: Inspect project tree loading and isNoProject logic
description: Desktop app grep for project tree loading state and sidebar project model
resource: agentmemory://observation/obs_muo1yvl0_86de3d695ac4
tags: ["Jotai atom", "project tree state", "isNoProject ordering", "SidebarProjectTree", "TypeScript", "commandrun"]
timestamp: 2026-09-30T11:59:35.265692+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 2
confidence: 1
---
# Summary

A terminal grep in the desktop app checked project tree loading/error state and the SidebarProjectTree and isNoProject model. Results show a $projectTreeLoading atom with true/false set pairs and isNoProject handling in both the store and sidebar model. This helps locate where project tree status flags and no-project entries are managed.

## Facts
- In ~/.hermes/hermes-agent/apps/desktop/src/store/projects.ts, line 65 exports const $projectTreeLoading = atom(false); lines 448 and 516 set it true, and lines 488 and 536 set it false.
- The grep for projectTreeError, TreeLoading, and TreeError displayed no matches in src/store/projects.ts; only $projectTreeLoading lines appeared.
- In src/app/chat/sidebar/projects/model.ts, lines 80 and 82 use isNoProject and filter projects into no-project and non-no-project groups.
- In src/store/projects.ts, line 234 checks if project.isAuto or project.isNoProject, line 10 declares type SidebarProjectTree, line 64 exports $projectTree as an atom of SidebarProjectTree[], and lines 112, 406, 554, and 556 reference SidebarProjectTree or projectRootCwd.

## Concepts
- Jotai atom
- project tree state
- isNoProject ordering
- SidebarProjectTree
- TypeScript

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/model.ts`

_Importance: 2 · Confidence: 1_
