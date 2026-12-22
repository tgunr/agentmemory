---
type: CommandRun
title: mini-suspend and mini-restore dry-run on mini.local
description: Terminal command checked suspend/restore plans, state file, and free RAM
resource: agentmemory://observation/obs_mta5zvrk_971e1fcfc131
tags: ["shell script dry-run", "system suspend/restore", "macOS vm_stat memory info", "commandrun"]
timestamp: 2026-08-26T14:03:51.816195+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 3
confidence: 1
---
# Summary

Ran a dry-run of mini-suspend.sh and mini-restore.sh on mini.local to inspect planned actions without making changes. The suspend plan quit no apps and left Ollama and background model servers running; the restore plan would relaunch PopClip only. The state file tracks PopClip, and free RAM was 13.1 GiB. Nothing was changed.

## Facts
- Host: mini.local
- mini-suspend --dry-run: 0 apps to quit; Ollama left RUNNING; TurboQuant/MacMLX background servers left running
- mini-restore --dry-run: 1 app to relaunch (PopClip); Ollama not restarted (TurboQuant is local provider)
- State file ~/.hermes/mini-suspend-state.txt contains: PopClip
- Current free RAM: 13.1 GiB
- Exit code: 0, no error

## Concepts
- shell script dry-run
- system suspend/restore
- macOS vm_stat memory info

## Files
- `~/.hermes/scripts/mini-suspend.sh`
- `~/.hermes/scripts/mini-restore.sh`
- `~/.hermes/mini-suspend-state.txt`

_Importance: 3 · Confidence: 1_
