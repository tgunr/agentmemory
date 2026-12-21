---
type: CommandRun
title: Git branch comparison: local vs main in hermes-agent
description: Terminal git log/merge-base/rev-list inspection at /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_munwvwcr_26f0007ff74a
tags: ["git branch comparison", "ahead/behind count", "merge-base ancestor check", "commandrun"]
timestamp: 2026-09-30T09:37:18.217020+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 3
confidence: 1
---
# Summary

Ran a series of git commands to compare the local and main branches in the hermes-agent repository. The results show local is significantly stale—13272 commits behind main, 16 commits ahead, and not merged into main—with its tip dating to September 5 versus main's September 29 tip. This indicates the local branch has diverged and requires substantial synchronization before merging.

## Facts
- local tip: b41e80da52 "Merge remote-tracking branch 'origin/main' into local" dated 2026-09-05
- local is NOT an ancestor of main (not fully merged)
- local is 16 commits ahead of main and 13272 commits behind main
- unique commits on local include multiple origin/main merges and feat: sidebar profile/connection switching
- main tip dated 2026-09-29 "fix(quick_commands): substitute $1/$@ args in slash command dispatch"
- Repository path: /Users/davec/.hermes/hermes-agent

## Concepts
- git branch comparison
- ahead/behind count
- merge-base ancestor check

## Files
- `/Users/davec/.hermes/hermes-agent`

_Importance: 3 · Confidence: 1_
