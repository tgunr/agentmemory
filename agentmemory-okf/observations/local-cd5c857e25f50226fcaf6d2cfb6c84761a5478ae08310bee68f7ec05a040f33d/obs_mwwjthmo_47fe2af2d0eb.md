---
type: file_edit
title: Update git-workflows documentation
description: Adding specific git workflow patterns and warnings
resource: agentmemory://observation/obs_mwwjthmo_47fe2af2d0eb
tags: ["git cherry-pick -x", "git merge-tree", "git workflow", "linter safety", "file_edit"]
timestamp: 2026-11-25T20:00:51.072040+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 5
confidence: 1
---
# Summary

The git-workflows documentation was patched to include best practices for complex git operations and safety warnings for linter usage. This helps prevent common mistakes like losing cherry-pick state or accidentally running destructive linting commands.

## Facts
- Added guidance on landing branch cuts from older bases using git cherry-pick -x instead of git merge to avoid re-merging stale stacks.
- Warned against using git stash during a cherry-pick as it drops CHERRY_PICK_HEAD.
- Added a critical warning regarding linter --fix usage with variables to prevent accidental project-wide rewrites if a cd command fails.

## Concepts
- git cherry-pick -x
- git merge-tree
- git workflow
- linter safety

## Files
- `git-workflows`

_Importance: 5 · Confidence: 1_
