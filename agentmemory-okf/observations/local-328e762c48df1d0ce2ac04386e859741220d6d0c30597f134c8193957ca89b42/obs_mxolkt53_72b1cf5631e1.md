---
type: CommandRun
title: Diagnose Atuin daemon error
description: Inspecting logs, binary version, and configuration
resource: agentmemory://observation/obs_mxolkt53_72b1cf5631e1
tags: ["daemon pidfile lock", "atuin", "process management", "commandrun"]
timestamp: 2026-12-15T11:07:38.247873+00:00
source: agentmemory
session_id: local-328e762c48df1d0ce2ac04386e859741220d6d0c30597f134c8193957ca89b42
importance: 5
confidence: 1
---
# Summary

The user ran a diagnostic command to investigate Atuin issues. The logs reveal a persistent pidfile lock error, suggesting the daemon is already running or a stale pidfile exists at /Users/davec/.local/share/atuin/atuin-daemon.pid.

## Facts
- Atuin daemon reports error: "daemon already running (pidfile lock busy at /Users/davec/.local/share/atuin/atuin-daemon.pid)"
- Atuin version is 18.22.0 (NO_GIT)
- Config file located at ~/.config/atuin/config.toml
- Logs indicate the error originates from crates/atuin/src/command/client/daemon.rs:119:17

## Concepts
- daemon pidfile lock
- atuin
- process management

## Files
- `/opt/homebrew/var/log/atuin.log`
- `/opt/homebrew/opt/atuin/bin/atuin`
- `~/.config/atuin/config.toml`
- `/Users/davec/.local/share/atuin/atuin-daemon.pid`

_Importance: 5 · Confidence: 1_
