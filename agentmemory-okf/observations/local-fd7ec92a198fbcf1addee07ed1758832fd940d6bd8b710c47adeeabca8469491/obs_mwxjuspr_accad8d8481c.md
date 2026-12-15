---
type: CommandRun
title: Inspect Git branches and worktrees
description: Checking repository state and active worktrees in hermes-agent
resource: agentmemory://observation/obs_mwxjuspr_accad8d8481c
tags: ["git worktree", "detached HEAD", "git branch", "commandrun"]
timestamp: 2026-11-26T12:49:38.271362+00:00
source: agentmemory
session_id: local-fd7ec92a198fbcf1addee07ed1758832fd940d6bd8b710c47adeeabca8469491
importance: 3
confidence: 1
---
# Summary

The user ran a composite command to audit the Git environment. This reveals the current active branch and identifies existing worktrees, including a specific project branch 'projects/nesting'.

## Facts
- Current branch is update_hermes_0234
- Branch 'projects/nesting' exists as a worktree at /Users/davec/.hermes/.git/modules/hermes-agent/.worktrees/merge-project
- A detached HEAD worktree exists at /Users/davec/.hermes/hermes-agent/.kilo/worktrees/foil-mailman

## Concepts
- git worktree
- detached HEAD
- git branch

## Files
- `/Users/davec/.hermes/hermes-agent`

_Importance: 3 · Confidence: 1_
