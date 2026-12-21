---
type: CommandRun
title: SSH tunnel status check: PID 75074 active via pve.local
description: Verified tunnel log, PID file, and config after repeated "Tunnel is already running" warnings
resource: agentmemory://observation/obs_mvaukizf_aeef48a81a9d
tags: ["SSH reverse tunnel", "ssh -R port forwarding", "process PID management", "JSON application configuration", "commandrun"]
timestamp: 2026-10-16T10:51:10.487245+00:00
source: agentmemory
session_id: 20261016_052544_912a20
importance: 2
confidence: 1
---
# Summary

Ran a diagnostic command to check the SSH tunnel log, PID, and configuration. The tunnel is healthy and stable at PID 75074, and the repeated "already running" warnings come from redundant launch attempts. The config confirms the reverse tunnel maps remote port 22223 on pve.local to local port 22222.

## Facts
- SSH tunnel PID 75074 is running with 23:32 elapsed time; process command is ssh -N -R 22223:localhost:22222 -o ExitOnForwardFailure=yes -o ServerAliveInterval=30 -o ServerAliveCountMax=3 davec@pve.local
- Log shows repeated "WARNING: Tunnel is already running" paired with "INFO: SSH tunnel is running (PID: 75074)" every ~1 minute, indicating harmless duplicate start attempts rather than a failure
- Config at ~/.boomerang/config.json: protocol ssh_tunnel, local_port 22222, remote_host pve.local, remote_port 22223, remote_user davec
- Applications mapped: vscode (/usr/local/bin/code), cursor (/Applications/Cursor.app/Contents/MacOS/Cursor), sublime (/Applications/Sublime Text.app/Contents/SharedSupport/bin/subl), atom (/Applications/Atom.app/Contents/Resources/app/atom.sh), finder (open -a Finder), terminal (open -a Terminal); default application is vscode
- Logging level info to ~/.boomerang/boomerang.log; security allows remote host "*", max_connections 10, connection_timeout 30

## Concepts
- SSH reverse tunnel
- ssh -R port forwarding
- process PID management
- JSON application configuration

## Files
- `~/.boomerang/tunnel.log`
- `~/.boomerang/tunnel.pid`
- `~/.boomerang/config.json`

_Importance: 2 · Confidence: 1_
