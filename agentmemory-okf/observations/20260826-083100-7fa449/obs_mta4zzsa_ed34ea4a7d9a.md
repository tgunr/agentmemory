---
type: FileRead
title: Read suspend-mini.sh RAM cleanup script
description: /Users/davec/.hermes/scripts/mini-suspend.sh
resource: agentmemory://observation/obs_mta4zzsa_ed34ea4a7d9a
tags: ["macOS shell script", "osascript System Events", "RAM management", "process suspension/resumption", "host-gated execution", "fileread"]
timestamp: 2026-08-26T13:35:57.415858+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 4
confidence: 1
---
# Summary

The agent read a bash script designed to free RAM on a Mac mini by quitting foreground GUI apps while preserving Hermes, Finder, and background model servers. The script supports dry-run and optional Ollama shutdown, saves application state for later restoration, and enforces host-specific execution.

## Facts
- Script path: /Users/davec/.hermes/scripts/mini-suspend.sh
- Host-gated: only runs on mini.local; exits with code 2 on other hosts
- Protected processes: Hermes and Finder are never quit
- Flags: --dry-run prints plan without changes; --ollama also stops Ollama server
- State files: $HOME/.hermes/suspend-mini-state.txt and $HOME/.hermes/suspend-mini-ollama.flag
- Background model servers (Ollama, TurboQuant-MLX, MacMLX) are left running by default
- Hermes gateway-ollama integration is explicitly excluded when stopping Ollama PIDs
- Quit sequence: osascript graceful quit, up to 8 seconds polling, then kill, then kill -9
- RAM measurement uses sysctl hw.pagesize and vm_stat free+inactive pages converted to GiB

## Concepts
- macOS shell script
- osascript System Events
- RAM management
- process suspension/resumption
- host-gated execution

## Files
- `/Users/davec/.hermes/scripts/mini-suspend.sh`

_Importance: 4 · Confidence: 1_
