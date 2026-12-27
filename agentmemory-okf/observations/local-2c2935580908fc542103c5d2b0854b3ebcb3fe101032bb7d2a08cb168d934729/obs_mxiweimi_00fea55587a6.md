---
type: CommandRun
title: Git remote and branch state inspection in hermes-agent repo
description: terminal command in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mxiweimi_00fea55587a6
tags: ["git remote", "branch tracking", "git rev-list", "repository synchronization", "commandrun"]
timestamp: 2026-12-11T11:24:03.402683+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the git repository state in ~/.hermes/hermes-agent, revealing two remotes (origin and upstream), branch tracking configuration, and significant divergence between local main and both remote branches. Local main is ahead of upstream/main by 10038 commits but behind by 18, while origin/main is far behind local main by 15866 commits.

## Facts
- Remotes: origin (git@github.com:tgunr/hermes-agent.git) and upstream (https://github.com/NousResearch/hermes-agent.git)
- branch.main.remote=origin, branch.main.rebase=true, branch.main.merge=refs/heads/main
- Commit SHAs: main=54fa12de, upstream/main=fde88fba, origin/main=97b7187a
- upstream/main vs main: 10038 ahead, 18 behind; origin/main vs main: 15 ahead, 15866 behind
- Command completed with exit code 0 in 1061ms

## Concepts
- git remote
- branch tracking
- git rev-list
- repository synchronization

## Files
- `~/.hermes/hermes-agent`

_Importance: 4 · Confidence: 1_
