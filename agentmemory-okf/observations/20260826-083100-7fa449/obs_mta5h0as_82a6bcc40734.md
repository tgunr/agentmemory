---
type: FileRead
title: Quick command naming notes for mini suspend/restore
description: Reference from the macos-memory-optimization skill defining slash command names and state files
resource: agentmemory://observation/obs_mta5h0as_82a6bcc40734
tags: ["quick commands", "shell scripts", "state files", "Hermes session resume", "YAML config", "macOS memory optimization", "fileread"]
timestamp: 2026-08-26T13:49:11.234044+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 2
confidence: 1
---
# Summary

A reference document from the macos-memory-optimization skill was read, specifying naming and configuration for suspend/restore commands. It defines the slash commands, state file paths, and YAML quick_commands registration. This matters for implementing and wiring the memory optimization commands consistently.

## Facts
- Use class-level slash commands `/mini-suspend` and `/mini-restore`.
- Quit list state file is `~/.hermes/mini-suspend-state.txt`; Ollama flag is `~/.hermes/mini-suspend-ollama.flag`.
- The `mini-*` prefix keeps the namespace short and scoped to the mini backend.
- `mini-restore` was chosen instead of `mini-resume` to avoid colliding with Hermes session resume settings.
- Config registration uses quick_commands entries of type exec pointing to `bash ~/.hermes/scripts/mini-suspend.sh` and `bash ~/.hermes/scripts/mini-restore.sh`.

## Concepts
- quick commands
- shell scripts
- state files
- Hermes session resume
- YAML config
- macOS memory optimization

## Files
- `/Users/davec/.hermes/skills/macos/macos-memory-optimization/references/quick-command-naming.md`

_Importance: 2 · Confidence: 1_
