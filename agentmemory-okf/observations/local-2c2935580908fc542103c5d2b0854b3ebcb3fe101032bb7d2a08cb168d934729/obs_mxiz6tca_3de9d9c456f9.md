---
type: Search
title: Retrieved git-workflows skill content
description: skill_view tool call for git-workflows succeeded
resource: agentmemory://observation/obs_mxiz6tca_3de9d9c456f9
tags: ["git-workflows", "Git workflows", "rebasing patch stack trunk", "remote branch detection", "ref ambiguity shadow branches", "search"]
timestamp: 2026-12-11T12:42:02.890266+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

The skill_view tool retrieved the git-workflows skill definition, which covers common Git workflows including staging/committing, branch synchronization, merges, and conflict resolution. The content emphasizes verifying remote HEAD branches before merging, handling ref ambiguity from local shadow branches, and rebasing patch stack trunks against upstream rather than merging. This matters as authoritative project guidance for Git operations.

## Facts
- Tool: skill_view with input name=git-workflows
- Task ID: 7ecb3191-9790-4388-b1f1-89186d463f13
- Duration: 58ms, status ok, no error
- Skill description: Use when staging commits, merging, or resolving conflicts.
- Key guidance: verify remote HEAD branch via git remote show, do not assume master
- Key guidance: local branches shadowing remote refs cause ambiguity; use full ref paths
- Key guidance: patch stack trunk should be rebased, never merged upstream
- Key guidance: never merge upstream into trunk to avoid repeated conflict resolution and hidden dropped commits

## Concepts
- git-workflows
- Git workflows
- rebasing patch stack trunk
- remote branch detection
- ref ambiguity shadow branches

_Importance: 5 · Confidence: 1_
