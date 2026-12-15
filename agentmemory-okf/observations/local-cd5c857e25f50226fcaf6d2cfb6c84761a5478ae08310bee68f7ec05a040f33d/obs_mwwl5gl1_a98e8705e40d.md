---
type: CommandRun
title: Search for parent_id usage and sidebar logic
description: Scanning codebase for project hierarchy and sidebar implementation
resource: agentmemory://observation/obs_mwwl5gl1_a98e8705e40d
tags: ["project hierarchy", "recursive tree filtering", "sidebar implementation", "subagent state management", "commandrun"]
timestamp: 2026-11-25T20:38:09.205853+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 4
confidence: 1
---
# Summary

The command searched for usages of 'parent_id' to understand project hierarchy and identified specific logic in the sidebar and status bar hooks. It also located 'projectOverview' and 'orderProjectsByIds' within the sidebar index file.

## Facts
- The 'parent_id' field is used in types/hermes.ts, workspace-groups.ts, and subagents.ts.
- Sidebar filtering logic for children is located in app/chat/sidebar/index.tsx at line 1010.
- use-statusbar-items.tsx uses parent_id to determine if a project is a root node.
- subagents.ts uses parent_id in its string representation and payload updates.

## Concepts
- project hierarchy
- recursive tree filtering
- sidebar implementation
- subagent state management

## Files
- `/Users/davec/.hermes/.git/modules/hermes-agent/.worktrees/merge-project/apps/desktop/src/types/hermes.ts`
- `/Users/davec/.hermes/.git/modules/hermes-agent/.worktrees/merge-project/apps/desktop/src/app/chat/sidebar/index.tsx`
- `/Users/davec/.hermes/.git/modules/hermes-agent/.worktrees/merge-project/apps/desktop/src/app/chat/sidebar/projects/workspace-groups.ts`
- `/Users/davec/.hermes/.git/modules/hermes-agent/.worktrees/merge-project/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `/Users/davec/.hermes/.git/modules/hermes-agent/.worktrees/merge-project/apps/desktop/src/store/subagents.ts`

_Importance: 4 · Confidence: 1_
