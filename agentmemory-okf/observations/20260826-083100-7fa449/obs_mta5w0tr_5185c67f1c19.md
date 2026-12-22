---
type: file_write
title: Created mini-suspend.sh to free RAM on mini.local
description: Writes a macOS bash script that suspends GUI apps while preserving model servers
resource: agentmemory://observation/obs_mta5w0tr_5185c67f1c19
tags: ["macOS memory management", "bash scripting", "app termination via osascript", "Ollama server management", "dry-run CLI flags", "file_write"]
timestamp: 2026-08-26T14:00:51.757668+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 6
confidence: 1
---
# Summary

Created /Users/davec/.hermes/scripts/mini-suspend.sh, a macOS bash utility for freeing RAM on mini.local while a remote session is active. It preserves Hermes, Finder, iTerm2, and default model servers, offers dry-run and Ollama-stop options, and was reported verified with lint skipped for shell scripts.

## Facts
- The write_file tool reported 5415 bytes written to /Users/davec/.hermes/scripts/mini-suspend.sh with verified true and lint skipped because no linter exists for .sh files.
- The script frees RAM on mini.local by quitting foreground GUI apps except Hermes, Finder, and iTerm2, plus a curated list of safe background utility apps.
- By default Ollama, TurboQuant-MLX, MacMLX, and background model servers remain running; --ollama also stops Ollama server for extra headroom.
- It supports --dry-run to print the plan without changes and --ollama to stop Ollama, and it refuses to run unless the hostname contains mini; the companion /mini-restore is described as restoring GUI apps and Ollama if stopped.
- It uses osascript System Events to enumerate foreground and background processes and uses vm_stat with sysctl hw.pagesize to calculate free RAM.
- State paths are $HOME/.hermes/mini-suspend-state.txt and $HOME/.hermes/mini-suspend-ollama.flag; the backdrop app list includes Google Drive, CleanShot X, ScreenFloat, Dropzone 5, PopClip, Paletro, Supercharge, Typinator, Hazel, Raycast, and Paste.
- Safety notes say not to add the Hermes gateway or Ollama to the backdrop quit list and warn that pkill -f loops can self-match the script argv and kill the SSH session.

## Concepts
- macOS memory management
- bash scripting
- app termination via osascript
- Ollama server management
- dry-run CLI flags

## Files
- `/Users/davec/.hermes/scripts/mini-suspend.sh`

_Importance: 6 · Confidence: 1_
