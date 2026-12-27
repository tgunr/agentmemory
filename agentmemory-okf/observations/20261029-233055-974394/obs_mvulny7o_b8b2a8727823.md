---
type: CommandRun
title: Git status inspection of hermes-agent repository
description: Ran branch, PR, and worktree queries via hermes_tools terminal
resource: agentmemory://observation/obs_mvulny7o_b8b2a8727823
tags: ["Git branches", "Git worktrees", "GitHub CLI authentication", "commandrun"]
timestamp: 2026-10-30T06:37:17.167436+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 4
confidence: 1
---
# Summary

Ran git branch -vv, gh pr list, and git worktree list against ~/.hermes/hermes-agent to inspect repository state. Found current branch fix/session-move-to-profile, local main significantly diverged from origin, PR listing blocked by missing GitHub authentication, and two worktrees including a detached foil-mailman worktree.

## Facts
- Current branch: fix/session-move-to-profile (e71d1e93f9), commit "feat(desktop,gateway): move a session to another profile from the row menu"
- Local main branch: 088f657ecf [tg/main: ahead 9738, behind 189]
- gh pr list returned HTTP 401: Requires authentication (https://api.github.com/graphql)
- Worktrees: /Users/davec/.hermes/.git/modules/hermes-agent (e71d1e93f9) and /Users/davec/.hermes/hermes-agent/.kilo/worktrees/foil-mailman (8630981230, detached HEAD)

## Concepts
- Git branches
- Git worktrees
- GitHub CLI authentication

## Files
- `~/.hermes/hermes-agent`
- `/Users/davec/.hermes/hermes-agent/.kilo/worktrees/foil-mailman`

_Importance: 4 · Confidence: 1_
