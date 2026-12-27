---
type: CommandRun
title: Dry-run of mini-suspend and mini-restore scripts on mini.local
description: Previewed suspend/restore plans without changing state
resource: agentmemory://observation/obs_mta5wj1q_6d0e9761327f
tags: ["dry-run preview", "memory management script", "suspend/restore workflow", "commandrun"]
timestamp: 2026-08-26T14:01:15.371752+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 4
confidence: 1
---
# Summary

Ran both ~/.hermes/scripts/mini-suspend.sh and mini-restore.sh in dry-run mode to preview their behavior on mini.local. Suspend would free RAM by quitting PopClip while keeping Ollama and TurboQuant/MacMLX model servers running; restore would relaunch no apps but restart Ollama. No system state was modified.

## Facts
- mini-suspend target host: mini.local; available RAM before: 7.4 GiB
- mini-suspend would quit 1 app: PopClip
- Ollama left running during suspend unless --ollama flag passed
- Background model servers (TurboQuant/MacMLX) always left running
- mini-restore would relaunch 0 apps
- mini-restore recorded Ollama as stopped by suspend and would restart via 'open -a Ollama'
- Both scripts support --dry-run and reported no changes made

## Concepts
- dry-run preview
- memory management script
- suspend/restore workflow

## Files
- `~/.hermes/scripts/mini-suspend.sh`
- `~/.hermes/scripts/mini-restore.sh`

_Importance: 4 · Confidence: 1_
