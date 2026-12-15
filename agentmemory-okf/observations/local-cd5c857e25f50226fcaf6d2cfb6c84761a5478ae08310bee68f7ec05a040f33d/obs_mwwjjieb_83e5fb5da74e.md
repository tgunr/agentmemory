---
type: file_edit
title: Refactor status bar hook and chat sidebar
description: Code manipulation via python script
resource: agentmemory://observation/obs_mwwjjieb_83e5fb5da74e
tags: ["code refactoring", "linting waivers", "React hooks", "file_edit"]
timestamp: 2026-11-25T19:53:05.507012+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 5
confidence: 1
---
# Summary

The user executed a script to reorganize code structure in the desktop app. Specifically, it repositioned a linting/health waiver in the status bar hook and cleaned up a Map creation in the chat sidebar index.

## Facts
- Moved a health waiver comment in `use-statusbar-items.tsx` from before `buildProjectHierarchyMenuItems` to after it.
- Removed a specific Map instantiation line in `app/chat/sidebar/index.tsx`.
- The waiver is used for `CC FUNC_LINES` regarding `usage-window plans`.

## Concepts
- code refactoring
- linting waivers
- React hooks

## Files
- `/Users/davec/.hermes/.git/modules/hermes-agent/.worktrees/merge-project/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `/Users/davec/.hermes/.git/modules/hermes-agent/.worktrees/merge-project/apps/desktop/src/app/chat/sidebar/index.tsx`

_Importance: 5 · Confidence: 1_
