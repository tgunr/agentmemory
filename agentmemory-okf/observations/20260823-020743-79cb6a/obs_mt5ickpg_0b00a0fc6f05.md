---
type: CommandRun
title: Verified Hermes install and carried quick_commands patch
description: Final git and config check for the Hermes Agent checkout
resource: agentmemory://observation/obs_mt5ickpg_0b00a0fc6f05
tags: ["Hermes Agent", "git branch tracking", "parked_branch_strategy", "quick_commands dispatch", "slash command argument substitution", "commandrun"]
timestamp: 2026-08-23T07:50:48.528502+00:00
source: agentmemory
session_id: 20260823_020743_79cb6a
importance: 2
confidence: 1
---
# Summary

A terminal check confirmed the active Hermes Agent install points to the git checkout at /Users/davec/.hermes/hermes-agent. Branch tg-main tracks origin/main with no upstream commits behind and one local commit ahead, and the config uses update_in_place for the parked branch strategy. The carried local commit 5dd05917e8 fixes quick_commands dispatch by substituting $1/$@ arguments.

## Facts
- Hermes Agent v0.20.5 (2026.8.19) reports upstream 4553e719 and local 5dd05917 with +1 carried commit; install directory is /Users/davec/.hermes/hermes-agent and install method is git.
- Current branch is tg-main tracking origin/main; status shows ahead 1, upstream commits behind 0, and local commits ahead 1.
- ~/.hermes/config.yaml line 779 sets parked_branch_strategy: update_in_place.
- Commit 5dd05917e8 has message "fix(quick_commands): substitute $1/$@ args in slash command dispatch", confirming the local quick_commands patch is carried on tg-main.

## Concepts
- Hermes Agent
- git branch tracking
- parked_branch_strategy
- quick_commands dispatch
- slash command argument substitution

## Files
- `/Users/davec/.hermes/hermes-agent`
- `/Users/davec/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
