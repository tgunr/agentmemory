---
type: FileRead
title: Read mini-suspend.sh RAM cleanup script
description: /Users/davec/.hermes/scripts/mini-suspend.sh
resource: agentmemory://observation/obs_mta5v3l0_1e72f19d88db
tags: ["shell script", "macOS osascript automation", "process management", "RAM optimization", "fileread"]
timestamp: 2026-08-26T14:00:08.673476+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 2
confidence: 1
---
# Summary

Read the mini-suspend.sh bash script, which frees RAM on mini.local by quitting foreground GUI apps while preserving Hermes, Finder, iTerm2, and background model servers. Supports --ollama and --dry-run flags, and uses osascript with graceful quit followed by kill -9 fallback.

## Facts
- Script quits foreground GUI apps on mini.local except Hermes, Finder, and iTerm2
- Ollama, TurboQuant-MLX, and MacMLX model servers are left running by default
- --ollama flag also stops Ollama server PIDs for extra memory headroom
- --dry-run flag prints the quit plan without making changes
- State file: $HOME/.hermes/mini-suspend-state.txt; Ollama flag: $HOME/.hermes/mini-suspend-ollama.flag
- Uses osascript to enumerate non-background processes and quit them, with kill -9 fallback
- Exits with code 2 if run on a host other than mini.local

## Concepts
- shell script
- macOS osascript automation
- process management
- RAM optimization

## Files
- `/Users/davec/.hermes/scripts/mini-suspend.sh`

_Importance: 2 · Confidence: 1_
