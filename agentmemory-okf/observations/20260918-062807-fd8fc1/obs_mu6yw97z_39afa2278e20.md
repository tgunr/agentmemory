---
type: CommandRun
title: Inspected git worktrees and branch divergence in hermes-agent
description: Ran git worktree list and rev-list comparisons via remote execute_code kernel
resource: agentmemory://observation/obs_mu6yw97z_39afa2278e20
tags: ["git worktree", "git rev-list branch divergence", "commandrun"]
timestamp: 2026-09-18T13:01:29.132180+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 5
confidence: 1
---
# Summary

The agent queried the git state of the hermes-agent repository to list active worktrees and measure how much the local branch diverges from main. The output reveals a detached HEAD worktree for foil-mailman plus the main worktree, with the local branch significantly behind main (4504 commits) while having 16 unique commits not on main.

## Facts
- git worktree list shows two worktrees: main at /Users/davec/.hermes/.git/modules/hermes-agent and a detached HEAD worktree at /Users/davec/.hermes/hermes-agent/.kilo/worktrees/foil-mailman
- main..local unique commit count: 16
- local..main behind count: 4504 commits
- Command executed on a reused remote kernel (execution_count 39) in 13.65 seconds

## Concepts
- git worktree
- git rev-list branch divergence

## Files
- `/Users/davec/.hermes/hermes-agent`
- `/Users/davec/.hermes/.git/modules/hermes-agent`
- `/Users/davec/.hermes/hermes-agent/.kilo/worktrees/foil-mailman`

_Importance: 5 · Confidence: 1_
