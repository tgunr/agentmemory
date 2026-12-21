---
type: CommandRun
title: Investigate profile CWD sync bug and profile_cwd_sync.sh script
description: Searched electron/main.cjs for cwd vars and inspected terminal shell init sync script
resource: agentmemory://observation/obs_mtk2rljm_ab26e7305399
tags: ["profile CWD synchronization", "terminal cwd inheritance bug", "shell init files", "YAML config parsing with awk", "Electron main.cjs", "commandrun"]
timestamp: 2026-09-02T12:31:08.237317+00:00
source: agentmemory
session_id: 20260902_071201_524efa
importance: 6
confidence: 1
---
# Summary

A terminal command inspected how the Hermes agent resolves working directories across profiles. It confirmed the Electron main process does not contain the cwd-related variables, and surfaced a workaround shell script that corrects the inherited CWD bug in web_server.py's config bridge ordering. This matters because profile switching previously left subprocesses in the wrong directory.

## Facts
- grep for HERMES_DESKTOP_CWD, terminal.cwd, TERMINAL_CWD in ~/.hermes/hermes-agent/electron/main.cjs returned no matches before the "===" marker, so those variables are not defined there
- ~/.hermes/scripts/profile_cwd_sync.sh syncs the shell CWD to the active profile's terminal.cwd and is placed in terminal.shell_init_files so it runs at shell startup
- Root cause described: when Desktop GUI switches profiles, subprocess inherits TERMINAL_CWD from the previous profile's config due to a bug in web_server.py config bridge ordering
- Script reads the correct profile's config.yaml via HERMES_HOME (default ~/.hermes) and fixes cwd at shell startup; if terminal.cwd is unset, it keeps inheriting parent cwd
- Extraction uses awk to match "terminal:" section then indented "cwd:" key, not any top-level cwd key; script output was truncated at 30 lines by sed -n '1,30p'

## Concepts
- profile CWD synchronization
- terminal cwd inheritance bug
- shell init files
- YAML config parsing with awk
- Electron main.cjs

## Files
- `~/.hermes/scripts/profile_cwd_sync.sh`
- `~/.hermes/hermes-agent/electron/main.cjs`

_Importance: 6 · Confidence: 1_
