---
type: CommandRun
title: Create tg-main branch and cherry-pick quick_commands fix
description: Branch tg-main created from origin/main; cherry-pick 8630981230 applied cleanly
resource: agentmemory://observation/obs_mt5ic3i8_222cfce27404
tags: ["git cherry-pick", "git branch tracking origin/main", "quick_commands slash command argument substitution", "slash command dispatch", "commandrun"]
timestamp: 2026-08-23T07:50:26.234483+00:00
source: agentmemory
session_id: 20260823_020743_79cb6a
importance: 6
confidence: 1
---
# Summary

The agent rebuilt a clean branch tg-main from a fresh origin/main and cherry-picked the local quick_commands fix, which substitutes $1/$@ arguments during slash command dispatch. The cherry-pick applied cleanly with an automatic merge in gateway/run.py, producing new commit 5dd05917e8.

## Facts
- Ran in ~/.hermes/hermes-agent
- git checkout -b tg-main origin/main created branch tracking origin/main
- git cherry-pick 8630981230 auto-merged gateway/run.py without conflicts
- New commit 5dd05917e8: "fix(quick_commands): substitute $1/$@ args in slash command dispatch"
- Original commit date Sat Aug 22 10:25:00 2026 -0500; 3 files changed, 73 insertions(+), 1 deletion(-)
- Command exited with code 0

## Concepts
- git cherry-pick
- git branch tracking origin/main
- quick_commands slash command argument substitution
- slash command dispatch

## Files
- `~/.hermes/hermes-agent/gateway/run.py`

_Importance: 6 · Confidence: 1_
