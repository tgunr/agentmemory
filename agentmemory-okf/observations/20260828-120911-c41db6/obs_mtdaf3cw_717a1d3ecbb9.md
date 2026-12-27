---
type: CommandRun
title: Kill stale SSH tunnel and relaunch Hermes desktop app
description: Terminal command run on macOS to manage processes and restart Hermes.app
resource: agentmemory://observation/obs_mtdaf3cw_717a1d3ecbb9
tags: ["SSH tunnel management", "Electron desktop app process", "Hermes application", "proceso de aplicación de escritorio", "commandrun"]
timestamp: 2026-08-28T18:30:58.494476+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

The command killed two stale SSH tunnel PIDs, discovered an active SSH session (PID 45491) connected to a remote host running hermes-agent environment, then attempted to relaunch the Hermes desktop application via /Applications/Hermes.app. The pgrep output revealed the actual running process was an SSH tunnel rather than a native MacOS/Hermes process, suggesting the desktop app may not have been running or the pgrep pattern didn't match after relaunch.

## Facts
- Killed stale SSH tunnel PIDs 44790 and 44791 via kill command
- Found running SSH process PID 45491 connected to davec@192.168.88.7 with ControlPath socket
- SSH session has hermes-agent environment variables (AI_AGENT, HERMES_AGENT) set
- Attempted to open /Applications/Hermes.app using macOS open command
- Changed directory to /Users/davec/.hermes/hermes-agent/apps/desktop within SSH session
- Final pgrep for MacOS/Hermes process did not return visible results
- Exit code was 0

## Concepts
- SSH tunnel management
- Electron desktop app process
- Hermes application
- proceso de aplicación de escritorio

## Files
- `/Applications/Hermes.app`
- `~/.ssh/id_rsa`
- `/Users/davec/.hermes/hermes-agent/apps/desktop`

_Importance: 5 · Confidence: 1_
