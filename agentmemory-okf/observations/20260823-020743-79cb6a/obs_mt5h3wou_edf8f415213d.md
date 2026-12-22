---
type: CommandRun
title: Git branch comparison: main vs tg/main in hermes-agent
description: Ran in ~/.hermes/hermes-agent to check remote tracking and branch divergence
resource: agentmemory://observation/obs_mt5h3wou_edf8f415213d
tags: ["git branch comparison", "git merge-base --is-ancestor", "divergent branches", "hermes-agent", "commandrun"]
timestamp: 2026-08-23T07:16:04.537605+00:00
source: agentmemory
session_id: 20260823_020743_79cb6a
importance: 3
confidence: 1
---
# Summary

A terminal command inspected the git state of ~/.hermes/hermes-agent, comparing the main and tg/main branches. The output shows the two branches have diverged: tg/main carries a single unique commit fixing slash command argument substitution, while main is 68 commits ahead with merges and remote bot routing work. Since neither branch is an ancestor of the other, they cannot be fast-forward merged and would require a rebase or merge to reconcile.

## Facts
- Remotes: origin (https://github.com/NousResearch/hermes-agent.git) and tg (git@github.com:tgunr/hermes-agent.git)
- 1 commit on tg/main not in main: 8630981230 fix(quick_commands): substitute $1/$@ args in slash command dispatch
- 68 commits on main not in tg/main, including merge commits and feat(desktop): route remote bot actions by connection
- main is NOT an ancestor of tg/main
- tg/main is NOT an ancestor of main — branches have diverged, not fast-forwardable

## Concepts
- git branch comparison
- git merge-base --is-ancestor
- divergent branches
- hermes-agent

## Files
- `~/.hermes/hermes-agent`

_Importance: 3 · Confidence: 1_
