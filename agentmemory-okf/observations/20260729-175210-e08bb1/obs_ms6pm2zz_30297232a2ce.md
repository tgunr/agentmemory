---
type: CommandRun
title: git stash pop in hermes-agent desktop app
description: Terminal command ran git stash pop in the desktop app directory
resource: agentmemory://observation/obs_ms6pm2zz_30297232a2ce
tags: ["git stash pop", "git branch status", "hermes-agent desktop app", "commandrun"]
timestamp: 2026-07-29T23:22:13.290866+00:00
source: agentmemory
session_id: 20260729_175210_e08bb1
importance: 5
confidence: 1
---
# Summary

A terminal command navigated to the hermes-agent desktop application directory and popped a git stash. The repository is on branch main, 4299 commits ahead of origin/main, and the stash pop succeeded with unstaged changes restored.

## Facts
- Executed command: cd ~/.hermes/hermes-agent/apps/desktop && git stash pop
- Current git branch is main
- Branch is ahead of origin/main by 4299 commits
- Stash pop restored changes not staged for commit
- Exit code was 0 with no error output

## Concepts
- git stash pop
- git branch status
- hermes-agent desktop app

## Files
- `~/.hermes/hermes-agent/apps/desktop`

_Importance: 5 · Confidence: 1_
