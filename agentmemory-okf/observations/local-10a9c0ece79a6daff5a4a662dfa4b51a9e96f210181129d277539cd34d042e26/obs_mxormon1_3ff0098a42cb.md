---
type: CommandRun
title: Check git status in OpenWarp
description: Running git status in ~/Work/OpenWarp
resource: agentmemory://observation/obs_mxormon1_3ff0098a42cb
tags: ["git status", "git branch", "unstaged changes", "commandrun"]
timestamp: 2026-12-15T13:57:03.421313+00:00
source: agentmemory
session_id: local-10a9c0ece79a6daff5a4a662dfa4b51a9e96f210181129d277539cd34d042e26
importance: 2
confidence: 1
---
# Summary

The user checked the repository status to assess the current working directory state. It reveals a significant delta from origin and an uncommitted change in the skills lock file.

## Facts
- Current branch is 'local'
- Branch is ahead of 'origin/local' by 394 commits
- File 'skills-lock.json' has unstaged modifications

## Concepts
- git status
- git branch
- unstaged changes

## Files
- `~/Work/OpenWarp/skills-lock.json`

_Importance: 2 · Confidence: 1_
