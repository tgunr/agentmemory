---
type: CommandRun
title: Git status of hermes-agent repo
description: Working tree has one unstaged modification and branch has diverged from tg/main
resource: agentmemory://observation/obs_mugd0lyl_b329f3551c18
tags: ["git status", "branch divergence", "unstaged changes", "commandrun"]
timestamp: 2026-09-25T02:46:42.474681+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

Ran git status in the hermes-agent repository. The local main branch has diverged significantly from tg/main (17202 vs 1 commits), and there is one unstaged modification to hermes_constants.py. No changes are staged.

## Facts
- Repository path: ~/.hermes/hermes-agent
- Current branch: main
- Branch and tg/main have diverged: 17202 local commits vs 1 remote commit
- Unstaged modification: hermes_constants.py
- No changes staged for commit

## Concepts
- git status
- branch divergence
- unstaged changes

## Files
- `~/.hermes/hermes-agent/hermes_constants.py`

_Importance: 4 · Confidence: 1_
