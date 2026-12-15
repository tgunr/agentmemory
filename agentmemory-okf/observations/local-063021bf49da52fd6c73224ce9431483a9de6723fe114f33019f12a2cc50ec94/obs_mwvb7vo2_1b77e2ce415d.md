---
type: Search
title: Search for projectTree state mutations
description: Searching for occurrences of $projectTree.set and projectTree assignment
resource: agentmemory://observation/obs_mwvb7vo2_1b77e2ce415d
tags: ["Jotai atoms", "state management", "$projectTree", "search"]
timestamp: 2026-11-24T23:12:19.730813+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 4
confidence: 1
---
# Summary

The search identified how the $projectTree atom is being updated throughout the application. This includes direct calls to .set() in various test suites and usage within the shell hooks.

## Facts
- $projectTree is defined as an atom in src/store/project-tree.ts
- Total of 20 matches found across several test files and components
- Mutations occur in workspace-session-target.test.ts, use-session-actions.test.tsx, and use-statusbar-items.tsx

## Concepts
- Jotai atoms
- state management
- $projectTree

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/project-tree.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions.test.tsx`

_Importance: 4 · Confidence: 1_
