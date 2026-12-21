---
type: FileRead
title: Profile CWD sync script read
description: Reading shell startup script that fixes terminal working directory per profile
resource: agentmemory://observation/obs_mtk2ryxi_f9b0a0a8ae2b
tags: ["shell profile synchronization", "config.yaml parsing", "terminal.cwd", "bash startup script", "fileread"]
timestamp: 2026-09-02T12:31:25.586446+00:00
source: agentmemory
session_id: 20260902_071201_524efa
importance: 4
confidence: 1
---
# Summary

Read a bash script that synchronizes the shell's current working directory to the active profile's terminal.cwd setting at startup. It addresses a bug where web_server.py's config bridge ordering causes subprocesses to inherit the wrong profile's CWD. The script locates config.yaml through HERMES_HOME, extracts terminal.cwd using awk, expands home shortcuts, and changes directory if the path exists.

## Facts
- Script path: /Users/davec/.hermes/scripts/profile_cwd_sync.sh
- Script runs at shell startup via terminal.shell_init_files
- Works around a bug in web_server.py where subprocesses inherit previous profile's TERMINAL_CWD due to config bridge ordering
- Reads config.yaml via HERMES_HOME env var (defaults to $HOME/.hermes)
- Parses terminal.cwd from YAML using an awk state machine that tracks the terminal section
- Expands ~ to $HOME and only cds if target directory exists, then exports TERMINAL_CWD
- File is 52 lines, 1572 bytes

## Concepts
- shell profile synchronization
- config.yaml parsing
- terminal.cwd
- bash startup script

## Files
- `/Users/davec/.hermes/scripts/profile_cwd_sync.sh`

_Importance: 4 · Confidence: 1_
