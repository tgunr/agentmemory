---
type: FileRead
title: Read mini-suspend.sh header and argument handling
description: Read first 25 of 134 lines of a Bash memory-freeing script for mini.local
resource: agentmemory://observation/obs_mta67i4r_23b6d01d75d3
tags: ["Bash scripting", "memory management", "remote Mac", "GUI application quitting", "Ollama", "model servers", "fileread"]
timestamp: 2026-08-26T14:09:47.399425+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 2
confidence: 1
---
# Summary

The read exposed the header and argument parsing of a Bash utility designed to release memory on the remote mini.local host while the user works from the MacBook. It preserves key model servers by default and provides dry-run and Ollama-specific modes, making its operational behavior important for safe memory management.

## Facts
- Script is /Users/davec/.hermes/scripts/mini-suspend.sh; total 134 lines, 5415 bytes; read only lines 1-25 with offset 1 and limit 25.
- Purpose: free RAM on mini.local while working remotely from the MacBook.
- Default behavior quits all foreground GUI apps except Hermes, Finder, and iTerm2, plus a curated list of safe background/utility apps such as login-item helpers that auto-relaunch.
- Ollama, TurboQuant-MLX, MacMLX, and background model servers are left running by default; --ollama stops Ollama's server for extra memory headroom.
- /mini-restore restores GUI apps and Ollama if it was stopped; flags are --ollama and --dry-run (print plan without changes).
- State files: $HOME/.hermes/mini-suspend-state.txt and $HOME/.hermes/mini-suspend-ollama.flag; script uses set -uo pipefail.

## Concepts
- Bash scripting
- memory management
- remote Mac
- GUI application quitting
- Ollama
- model servers

## Files
- `/Users/davec/.hermes/scripts/mini-suspend.sh`

_Importance: 2 · Confidence: 1_
