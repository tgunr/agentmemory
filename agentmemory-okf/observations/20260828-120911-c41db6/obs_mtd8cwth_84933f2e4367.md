---
type: CommandRun
title: Relaunch Hermes desktop app and verify process
description: Checked Hermes process before and after open -a relaunch attempt
resource: agentmemory://observation/obs_mtd8cwth_84933f2e4367
tags: ["macOS process management", "Hermes desktop app", "open -a relaunch", "SSH ControlMaster", "environment snapshot", "commandrun"]
timestamp: 2026-08-28T17:33:17.474841+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

The agent checked for running Hermes processes, found PID 7121, attempted to relaunch the Hermes desktop app via `open -a`, and verified after a 4-second wait that the same Hermes process remained active. An associated SSH tunnel process was also observed. The relaunch did not appear to spawn a new Hermes process distinct from the existing one.

## Facts
- Hermes app path: /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app
- Hermes process PID 7121 was running before and after the relaunch attempt
- SSH control master process PID 9544 connected to davec@192.168.88.7 via hermes-ssh socket
- Command used pgrep to detect Hermes processes and open -a to relaunch the app
- Environment snapshot script: /tmp/hermes-snap-90c4abf818a2.sh

## Concepts
- macOS process management
- Hermes desktop app
- open -a relaunch
- SSH ControlMaster
- environment snapshot

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app`
- `/tmp/hermes-snap-90c4abf818a2.sh`

_Importance: 4 · Confidence: 1_
