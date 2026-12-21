---
type: CommandRun
title: Inspected terminal cwd sync script and SSH process env
description: Checked PID 78188 and parent, environment variables, and ~/.hermes/scripts/profile_cwd_sync.sh
resource: agentmemory://observation/obs_mtk2yfin_75a970e2abe6
tags: ["terminal CWD synchronization", "profile configuration", "shell initialization", "YAML parsing with awk", "environment variables", "commandrun"]
timestamp: 2026-09-02T12:36:27.019888+00:00
source: agentmemory
session_id: 20260902_073357_20517b
importance: 5
confidence: 1
---
# Summary

The terminal command checked whether an SSH process and parent were visible and whether TERMINAL_CWD was present in their environment; neither check produced output. It then displayed profile_cwd_sync.sh, a startup hook that syncs shell CWD to the active profile's terminal.cwd to compensate for a profile-switch cwd inheritance bug.

## Facts
- The command exited 0.
- ps for PID 78188 and its parent returned no process rows, so the target SSH process and parent were not present or not visible.
- Grep of ps eww output for TERMINAL_CWD, PWD, and HOME produced no matches.
- profile_cwd_sync.sh is a bash script intended for terminal.shell_init_files so it runs when the shell starts.
- The script reads the active profile config at ${HERMES_HOME:-$HOME/.hermes}/config.yaml to fix the shell CWD inherited from a previous profile after Desktop GUI profile switches.
- It documents a web_server.py config bridge ordering bug where the subprocess inherits TERMINAL_CWD from the previous profile configuration.
- It extracts terminal.cwd with awk from the terminal section rather than any cwd key, strips surrounding quotes, expands ~, and only cd if the directory exists, then exports TERMINAL_CWD.
- If config is absent or terminal.cwd is unset, it exits and keeps current behavior without changing CWD.

## Concepts
- terminal CWD synchronization
- profile configuration
- shell initialization
- YAML parsing with awk
- environment variables

## Files
- `~/.hermes/scripts/profile_cwd_sync.sh`
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
