---
type: discovery
title: Pushing fix/kanban-worker-spawn to tg/main would carry 21857 commits
description: tg/main is far behind origin/main; branch is based on origin/main
resource: agentmemory://observation/obs_munxwwrg_406ac8e12025
tags: ["git push safety", "branch divergence", "cherry-pick vs rebase", "discovery"]
timestamp: 2026-09-30T10:06:05.018215+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 8
confidence: 1
---
# Summary

The branch fix/kanban-worker-spawn is based on origin/main, while tg/main lags far behind origin/main. A direct push to tg/main would carry 21857 commits rather than the intended single commit. The actual change is small (two files, ~61 insertions), so the push must be rebased or cherry-picked onto tg/main instead of pushing the branch tip.

## Facts
- git rev-list --count fix/kanban-worker-spawn --not tg/main = 21857 commits
- Only 1 commit (bc215b080f) is unique vs origin/main: fix(gateway,kanban): fall back to the installation-bound launcher argv
- Changed files vs origin/main: gateway/run.py (+22/-2) and hermes_cli/kanban_db_dispatch.py (+43/-2)
- Remote tg points to git@github.com:tgunr/hermes-agent.git
- Pushing the branch as-is to tg/main would replay the entire origin/main..tg/main divergence, not just the single fix

## Concepts
- git push safety
- branch divergence
- cherry-pick vs rebase

## Files
- `gateway/run.py`
- `hermes_cli/kanban_db_dispatch.py`

_Importance: 8 · Confidence: 1_
