---
type: CommandRun
title: Git log and status on main-upstream-merged branch
description: ~/.hermes/hermes-agent repository
resource: agentmemory://observation/obs_ms68gubx_4f7bf6752b8b
tags: ["git workflow", "branch status", "commandrun"]
timestamp: 2026-07-29T15:22:15.306673+00:00
source: agentmemory
session_id: 20260729_083331_2ab38b
importance: 2
confidence: 1
---
# Summary

Checked recent history and working tree state of the hermes-agent repo. The branch is up to date with a series of recent feature and fix commits, and there are no uncommitted changes.

## Facts
- Branch: main-upstream-merged
- Latest 8 commits include desktop features (cross-profile pulse indicators, /project slash command, /model picker reveal), TUI per-session cost display, gateway fixes (terminal config bridge scoping, profile reporting from HERMES_HOME, BlueBubbles echo loop), CLI /route slash command, and cron env-injected credential test
- Working tree is clean (git status --short produced no output)

## Concepts
- git workflow
- branch status

## Files
- `~/.hermes/hermes-agent`

_Importance: 2 · Confidence: 1_
