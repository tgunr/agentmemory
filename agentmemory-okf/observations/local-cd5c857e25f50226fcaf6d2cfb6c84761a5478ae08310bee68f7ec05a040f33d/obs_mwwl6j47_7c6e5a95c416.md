---
type: FileRead
title: Read projects.ts store implementation
description: Examining project creation logic and optimistic cache management
resource: agentmemory://observation/obs_mwwl6j47_7c6e5a95c416
tags: ["optimistic UI", "stateless RPC", "TypeScript interfaces", "cache reconciliation", "fileread"]
timestamp: 2026-11-25T20:38:59.143864+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 5
confidence: 1
---
# Summary

The user read the projects store implementation to understand how new projects are created, how AI-generated ideas are handled, and how the optimistic UI state is managed via snapshots.

## Facts
- CreateProjectInput interface includes fields for name, folders, primaryPath, slug, description, icon, color, boardSlug, use, idea, and dropPlacement.
- generateProjectIdea uses a stateless 'llm.oneshot' RPC to generate a markdown-formatted project idea.
- writeProjectIdea attempts to write an IDEA.md file to the project's primary folder using writeDesktopFileText.
- The application uses an optimistic cache layer for projects (projects, tree, and active pointer) that performs background reconciliation and rollbacks on failure.

## Concepts
- optimistic UI
- stateless RPC
- TypeScript interfaces
- cache reconciliation

## Files
- `/Users/davec/.hermes/.git/modules/hermes-agent/.worktrees/merge-project/apps/desktop/src/store/projects.ts`

_Importance: 5 · Confidence: 1_
