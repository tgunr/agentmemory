---
type: CommandRun
title: Inspect Git configuration and branch state
description: Exploring the local repository environment in hermes-agent
resource: agentmemory://observation/obs_mxnlh1fu_6389aed17ce6
tags: ["git aliases", "git branch tracking", "git rerere", "git rebase autostash", "commandrun"]
timestamp: 2026-12-14T18:16:56.202002+00:00
source: agentmemory
session_id: local-1137f7085b718519b9e6eb0b02279f64604e62fe748871abdd688cefb0d501f4
importance: 3
confidence: 1
---
# Summary

The agent executed a diagnostic command to understand the Git environment. It revealed a complex setup with many aliases and specific branch tracking relationships, while also confirming the absence of a local 'main' branch.

## Facts
- Extensive list of custom git aliases configured (e.g., alias.st, alias.gg, alias.tgpush)
- Branch 'local' is tracking 'origin/local' and is 8 commits ahead
- Branch 'main_my_old' is tracking 'origin/main' and is 15 ahead, 27795 behind
- Branch 'up/main' is tracking 'upstream/main' and is 16 commits behind
- The 'main' branch does not exist locally (rev-parse failed)
- git rerere cache is not initialized
- rebase.autostash is set to true

## Concepts
- git aliases
- git branch tracking
- git rerere
- git rebase autostash

## Files
- `/Users/davec/.hermes/hermes-agent/.git`

_Importance: 3 · Confidence: 1_
