---
type: CommandRun
title: Git state check for hermes-agent repository
description: Ran branch/status/log in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mufmq68f_3f20be6f75c9
tags: ["git", "repository state inspection", "commit history", "commandrun"]
timestamp: 2026-09-24T14:30:45.516323+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 3
confidence: 1
---
# Summary

Inspected the git state of the hermes-agent repository to confirm the active branch, check for uncommitted changes, and review recent commit history. The repo is on main with a clean working tree and five recent commits covering shell command support, TUI improvements, and API server fixes.

## Facts
- Current branch: main
- Working directory: ~/.hermes/hermes-agent
- No uncommitted changes (git status --short returned empty)
- Latest commit: 41fd05565a feat(bang_shell): support ! commands in WebUI/desktop/dashboard via gateway dispatch
- Recent commits include TUI provider usage meter, quick_commands $1/$@ fix, API server memory provider per session, and TUI gateway compress test

## Concepts
- git
- repository state inspection
- commit history

## Files
- `~/.hermes/hermes-agent`

_Importance: 3 · Confidence: 1_
