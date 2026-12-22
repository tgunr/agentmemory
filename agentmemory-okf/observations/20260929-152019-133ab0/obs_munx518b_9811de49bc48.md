---
type: CommandRun
title: Git branch comparison shows tg/main is far behind local main
description: cwd /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_munx518b_9811de49bc48
tags: ["git rev-list", "remote branch comparison", "hermes-agent", "commandrun"]
timestamp: 2026-09-30T09:44:24.441311+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 4
confidence: 1
---
# Summary

Ran git rev-list and git log commands to compare local main against origin/main and tg/main remotes in the hermes-agent repository. Results show local main is significantly ahead of both remotes, with tg/main approximately one month behind origin/main and thousands of commits behind local main, indicating the tg remote is stale.

## Facts
- local main vs origin/main: local is 2 commits ahead, origin/main is 1207 commits ahead
- local main vs tg/main: local is 20651 commits ahead, tg/main is 1 commit ahead
- origin/main tip: f42f579cf8, 2026-09-30 00:59:14 -0400, Merge pull request #128011 from rroverin/fix/escape-drift-newline-doubling
- tg/main tip: 8630981230, 2026-08-22 10:25:00 -0500, fix(quick_commands): substitute $1/$@ args in slash command dispatch
- tg/HEAD points to tg/main
- tg remote branches: tg/HEAD, tg/bot/js-autofix, tg/fix/discovered-repos-cross-profile-leak, tg/fix/discovered-repos-cross-profile-leak-clean, tg/fix/gateway-profile-terminal-cwd, tg/fix/profile-cwd-config-bridge-order, tg/local, tg/main

## Concepts
- git rev-list
- remote branch comparison
- hermes-agent

## Files
- `/Users/davec/.hermes/hermes-agent`

_Importance: 4 · Confidence: 1_
