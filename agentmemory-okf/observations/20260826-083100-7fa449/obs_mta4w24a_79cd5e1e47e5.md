---
type: FileRead
title: suspend-mini.sh memory management script
description: Read shell script that frees RAM on mini.local while preserving Hermes, Finder, and model servers
resource: agentmemory://observation/obs_mta4w24a_79cd5e1e47e5
tags: ["shell script", "macOS memory management", "osascript GUI automation", "Hermes process protection", "Ollama server lifecycle", "fileread"]
timestamp: 2026-08-26T13:32:53.815387+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 5
confidence: 1
---
# Summary

Read the suspend-mini.sh script, which frees RAM on a macOS mini by quitting GUI applications while protecting Hermes (the backend being driven) and Finder. It supports --ollama to also stop Ollama's server and --dry-run for planning. The script gathers running apps via osascript, skips protected ones, and attempts graceful quit followed by force kill if needed.

## Facts
- Script path: /Users/davec/.hermes/scripts/suspend-mini.sh
- Only runs on hosts matching *mini*; refuses on other hosts with exit code 2
- Quits foreground GUI apps except protected apps: Hermes and Finder
- Ollama, TurboQuant-MLX, MacMLX, and background model servers are left running by default
- Flags: --ollama stops Ollama server PIDs; --dry-run prints plan without changes
- State file: $HOME/.hermes/suspend-mini-state.txt; Ollama flag: $HOME/.hermes/suspend-mini-ollama.flag
- Uses osascript to list non-background processes and quit apps gracefully, then kill -9 if needed
- ram_free() computes free+inactive pages via sysctl hw.pagesize and vm_stat, output in GiB
- Output was truncated at line 91 inside the app-quitting loop

## Concepts
- shell script
- macOS memory management
- osascript GUI automation
- Hermes process protection
- Ollama server lifecycle

## Files
- `/Users/davec/.hermes/scripts/suspend-mini.sh`

_Importance: 5 · Confidence: 1_
